# Decision log

The decisions behind Timber's design, with their reasons and the alternatives we rejected. Newest decisions go at the bottom. Don't edit an accepted decision; add a new one that supersedes it.

Status values: **Accepted**, **Proposed** (awaiting sign-off), **Superseded by D-xxx**.

---

## D-001 · Cargo workspace with a shared `timber-core`
- **Status:** Accepted · 2026-10-21
- **Decision:** Split the project into crates:
  - `timber-core`: pure Rust, no I/O, builds for native and wasm
  - `timber-ui`: Leptos
  - `timber-desktop`: Tauri
- **Why:** Parsing, compiling, formatting and diffing are shared by the desktop backend and the wasm UI. Keeping I/O out of core means it can be tested with plain `cargo test`.

## D-002 · SSH runs natively in a Tauri backend
- **Status:** Accepted · 2026-10-21. Supersedes two rejected approaches.
- **Decision:** russh runs in the Tauri backend and opens TCP connections directly.
- **Rejected 1: a native helper server that runs the system `ssh` binary.** The goal is SSH inside the app, not shelling out to another program.
- **Rejected 2: russh compiled to wasm, behind a WebSocket↔TCP relay**, the model used by [sshclient-wasm](https://github.com/VerdigrisTech/sshclient-wasm). russh does build for `wasm32-unknown-unknown` (verified with russh 0.64.1 and `ring`). But a browser cannot listen on or open TCP sockets, so the relay can't live inside the wasm. Chrome's Direct Sockets API is limited to Isolated Web Apps. That would have meant shipping a relay binary alongside the UI anyway.
- **Why:** One reliable application, with no separate helper to ship. Native SSH removes the relay entirely and gives us ssh-agent, `~/.ssh/config` and `known_hosts`.

## D-003 · Tauri v2 desktop app, cross-platform
- **Status:** Accepted · 2026-10-21
- **Decision:** Ship one Tauri v2 application for Linux, Windows and macOS.
- **Rejected:**
  - **A single native binary that serves the UI to a browser.** Feels less like an app (localhost port, browser tab, possible firewall prompt), and SSH would still take the long route.
  - **Pure native egui.** A true single binary with no webview, but it would mean dropping Leptos, and rich panels (source viewer, property tables) are harder to build.
- **Accepted cost:** on Linux the app depends on the system WebKitGTK. The AppImage bundles it.

## D-004 · Leptos (CSR) for the UI; graph drawn on a canvas
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - Leptos 0.8, client-side rendering, built with trunk.
  - The graph is a `<canvas>` inside a Leptos component, driven by a `requestAnimationFrame` loop.
  - Leptos signals only hold what's visible and selected, never per-frame positions.
- **Why:** Leptos keeps the whole UI in Rust, sharing types with the core. A canvas stays smooth with hundreds of animated nodes, where reactive DOM/SVG updates wouldn't.

## D-005 · A web build of the same UI, with desktop features greyed out
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - The UI talks to a `Backend` interface, and picks `TauriBackend` or `WebBackend` at runtime by checking whether it's inside Tauri. One build serves both.
  - In the web build, SSH, open-in-editor and other desktop-only features stay visible but disabled, labelled *"Requires the desktop app"*.
- **Why:** File-only viewing with nothing to install is useful, and it costs little if we plan for it from the start.

## D-006 · Web build: opening folders is Chromium-only
- **Status:** Superseded by D-017 · 2026-10-21
- **Decision:**
  - The web build opens folders with `showDirectoryPicker` and reads files lazily.
  - On Firefox/Safari, folder opening is greyed out ("Requires Chrome/Edge or the desktop app"). Opening single files still works.
- **Why:** The fallback, `<input webkitdirectory>`, reads every file into memory up front. That's around 1 GB for a full kernel tree.
- **Revisit:** if Firefox ships the File System Access API.

## D-007 · Accepted host keys go to Timber's own `known_hosts`
- **Status:** Accepted · 2026-10-21. The changed-key rule is superseded by D-028.
- **Decision:**
  - Host keys are trusted on first use.
  - Timber reads `~/.ssh/known_hosts` but never modifies it.
  - New keys are written to a `known_hosts` file in Timber's app data directory.
  - A changed key is a hard stop. Removing the old entry is done in Settings, not by clicking through.

## D-008 · Opening files in an editor
- **Status:** Superseded by D-026 · 2026-10-22
- **Decision:** Try these in order:
  1. `$VISUAL`, then `$EDITOR`. Terminal editors are launched in the platform terminal.
  2. VS Code (`code -g file:line:col`).
  3. A custom command template in Settings, e.g. `{file}` / `{line}` / `{col}` placeholders.

## D-009 · Apply overlays onto base trees
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - Implement overlay application in `timber-core` as part of milestone 4. Details are in DESIGN §5.4.
  - It covers `.dtbo` and `.dtso` files and Makefile `*-dtbs` composites.
  - Overlay contents are recorded in the source map.
- **Why:**
  - Kernel Makefiles increasingly define boards as base + overlays.
  - Many devices boot with overlays already applied (Raspberry Pi `dtoverlay=`, capes, U-Boot `fdtoverlay`). Diffing the live tree against an unpatched base would show those changes as false differences.
  - Merging reuses the compiler's `&label { }` code.
- **Limitation:** label-targeted fragments need the base tree's `__symbols__`. Trees compiled from source always have them; prebuilt DTBs need `dtc -@`.

## D-010 · Folder-based DTS with config-driven board detection
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - The input is a local BSP or kernel folder.
  - Includes resolve the way the kernel's `-I` paths do.
  - Active boards come from evaluating the dts Makefiles' `dtb-$(CONFIG_…)` lines against a config. The config can be a `.config`/defconfig, `/proc/config.gz` read over SSH, or a Yocto `KERNEL_DEVICETREE` line.
  - When connected over SSH, the board whose `compatible` matches the device is selected automatically.
  - We don't parse the full Kconfig language.
- **Why:** Opening a BSP folder should show the "active" layout. The Makefiles plus `.config` values are what actually decide which boards get built.

## D-011 · Interaction: drill-down popup and global search
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - **Child popup:** clicking a node opens a popup with the filter already focused.
    - `Enter` adds the child and moves the popup onto it.
    - `Ctrl+Enter` adds it and stays.
    - `Backspace` in an empty filter goes back up to the parent.
  - **Global search (top-left):** searches node names, labels, aliases and `compatible` strings. Each result has a chip saying which of those matched. Selecting one adds every node on the path from the root.

## D-012 · Source-vs-live diff is in scope
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - Diff any two trees: typically the live tree from SSH against the tree compiled from the source folder.
  - Phandle numbers differ between compilations, so phandle cells are rewritten to the target node's path before comparing.
  - Details are in DESIGN §7.

## D-013 · The DTS compiler matches `dtc` exactly
- **Status:** Accepted · 2026-10-21. Replaces the original non-goal "byte-for-byte dtc compatibility".
- **Decision:** Compiled trees must be structurally identical to `cpp | dtc` output: the same nodes, properties, order, values and phandle numbers. The behaviours this requires are listed in DESIGN §5.2.
- **Why:**
  - **It turned out to be achievable.** The kernel golden test reached zero differences across all 3,733 arm64/arm/riscv boards and overlays.
  - **It makes the diff more trustworthy (D-012).** A tree compiled from source matches what `dtc` would have produced for the device. Even phandle numbers can be compared directly when the device was built from the same sources.
  - **Users see the same property and child order** they would see with `dtc -O dts`.

## D-014 · Golden tests use an external kernel checkout
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - Hand-written MIT fixtures live in the repo.
  - The full-kernel comparison runs against a checkout pointed to by `TIMBER_KERNEL_DIR`. A sparse, shallow clone is enough. CI does the same.
- **Why:** Kernel dts files and `dt-bindings` headers are under a mix of GPL-2.0 and dual licenses. Vendoring them would bring that licensing into the repo. Testing against the whole kernel is also far more thorough than a vendored slice.

## D-015 · Clicking a popup row toggles it
- **Status:** Accepted · 2026-10-21. Refines D-011.
- **Decision:**
  - Clicking a child in the popup adds it, or removes it with its subtree if it's already in the web (marked ✓).
  - The keyboard flow is unchanged: `Enter` drills down, `Ctrl+Enter` adds and stays.
- **Why:** With checkmarks, the expected behaviour of a click is to toggle. It also gives a mouse-only way to prune the web without hunting for the node on the canvas.

## D-016 · Node colours use the validated dataviz palette
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - The eight colour-coded kinds take the reference categorical palette, in fixed order, stepped separately for light and dark.
  - Root and data-only nodes stay neutral grey.
- **Why:**
  - The palette passed the validator in both modes. The worst adjacent pair still has CVD ΔE 9.1 in light mode and 8.4 in dark, and normal-vision ΔE 19.6 / 19.3.
  - Three light-mode hues are below 3:1 contrast against the background. That's acceptable because every node also has a visible text label and an outline, so kind is never shown by colour alone. The legend and the panel's kind text also name the kind.

## D-017 · Web build: source folders work in every browser
- **Status:** Accepted · 2026-10-21. Supersedes D-006.
- **Decision:** The web build adds folders with `<input type="file" webkitdirectory>` in all browsers.
- **Why:**
  - D-006 rested on a wrong premise: that `webkitdirectory` reads every file into memory up front. It doesn't. The browser lists the files as lazy `File` handles, and contents are read only when we ask.
  - We read only `.dts`/`.dtsi`/`.dtso`/`.h` files, and in a kernel tree only the dts, `dt-bindings` and `uapi` directories. Picking a whole kernel checkout therefore costs a directory listing plus tens of MB of reads.
- **Trade-off:** There's no handle to re-read later, so picking up edits means adding the folder again. `showDirectoryPicker` (Chromium-only, needs unstable `web-sys` APIs) could add a Reload button later; the desktop app gets a real file watcher.

## D-018 · One Sources panel; DTBs are annotated from source folders
- **Status:** Accepted · 2026-10-21
- **Decision:** A single **Sources** panel replaces "Open…". It holds:
  - the tree shown: a DTB, a board from the folders, or later a live device
  - any number of source folders and files

  When a DTB is shown and sources exist, the app matches the DTB to a board by root `compatible`/`model`, compiles that board, and maps nodes by path. That gives DTB nodes source locations, "differs from source" markers (references compared by target path), "not in source" and "only in source". Details are in DESIGN §7a.
- **Why:** The common workflow is a DTB *plus* the kernel/BSP directories it came from, both to find where things are defined and to compare.
- **Scope:** This brings the folder half of M4 and a light version of M6 forward, ahead of the Tauri shell (M3), as a new milestone M2b.

## D-019 · Image export: SVG and PNG
- **Status:** Accepted · 2026-10-21
- **Decision:**
  - The Export menu offers SVG (vector, for documentation) and PNG (2×, for sharing), alongside `.dts`/`.dtb`.
  - Defaults: the whole web, light theme, legend and title included.
  - One `Painter`-based drawing routine renders the screen, PNG and SVG.
- **Why:** Views get shared between people and put into documentation.

## D-020 · Shortcuts popup on first visit
- **Status:** Accepted · 2026-10-21
- **Decision:** A keyboard and mouse help popup appears on the first visit, with "Don't show on startup". `?` and a toolbar button reopen it.

## D-021 · Matching DTBs to bespoke boards
- **Status:** Accepted · 2026-10-21. Refines D-018.
- **Decision:** Matching runs in two stages:
  - **Shortlist** by file name, then root `compatible`, then `model`.
  - **Confirm by content:** compile the top candidates and score node coverage and property agreement.

  It's backed up by:
  - a manual board override, remembered per DTB file name, plus "use this .dts file"
  - a build-defines field (`-D`)
  - "likely set by U-Boot" hints on commonly patched properties
  - labels from the source for DTBs without `__symbols__`

  Details are in DESIGN §7a.
- **Why:** Custom boards frequently keep an EVK's `compatible`, have variants that share one, or live in Yocto layers and vendor kernels with unusual layouts. A content score makes the custom board win over the EVK it was copied from. Yocto is the common case, and BSP/vendor kernels vary wildly, so the override and folder sourcing matter most. U-Boot is the only boot-time patcher assumed for now.
- **Validation:** The cheap scan, which follows `#include`s for variant boards, agrees with a full compile for 3,317 of 3,326 kernel arm64/arm boards. The rest declare no root `compatible` anywhere in their own sources, or build it from a macro. Content scoring covers those.

## D-022 · Web build: read folders in place where the browser allows
- **Status:** Accepted · 2026-10-22. Refines D-017.
- **Decision:**
  - **Chrome/Edge:** the directory access API (`showDirectoryPicker`). It's called dynamically, so `web-sys`'s unstable flag isn't needed.
    - Folders are read in place, with a "view files" prompt.
    - The walk skips hidden directories, and inside a kernel tree everything except `arch/*/boot/dts`, `include/dt-bindings` and `include/uapi`.
    - Entries get a **Reload** button that re-reads them after edits, asking for permission again if it lapsed.
  - **Firefox/Safari:** the `webkitdirectory` picker stays as the fallback.
  - **Wording:** the Sources panel says plainly that files never leave the computer. With the fallback it explains that the browser's "upload" wording is misleading.
- **Why:** Chrome's folder picker asks "Upload 8,000+ files?". Nothing is uploaded, but the wording is alarming, and the old picker listed every file in the folder. A page still can't open a path without a picker; true direct access is the desktop app (M3).
- **Known gap:** Not verified on a real disk: whether Chromium's directory API follows **symlinked** files, such as `include/dt-bindings/input/linux-event-codes.h` → `uapi`. Boards that include those headers may report a missing include in the web build. The desktop app reads the disk directly and isn't affected.

## D-023 · Differences from source are visible everywhere, all treated alike
- **Status:** Accepted · 2026-10-22
- **Decision:** When a DTB is linked to its source, every node is classed as *same*, *differs (n properties)*, or *not in source*. That's shown in five places:
  - **Graph:** an amber pill on the node (`Δ2`, or `new` for not in source), a dashed amber ring for nodes not in the source, and the hidden-children badge turns amber with a count when differences are hidden below (`+257 · 3Δ`). Exports include these markers.
  - **Child popup:** the same pills on rows, plus "nΔ below".
  - **Node panel header:** a chip, e.g. "2 differences from source" or "3 differ below".
  - **Toolbar:** "N differ from source", which **shows the differences**: every differing node is added to the web and the view is fitted.
  - **Sources panel:** a summary with the same "Show differences" action.
- **U-Boot differences** (D-021) are treated like any other difference. The "likely set by U-Boot" chip stays in the node panel as information only.
- **Why:** Only the property rows in the node panel showed that a node like `/chosen` differed, so differences were invisible on the graph.
- **Markers are text pills** ("Δ2", "new"), not coloured dots, so they stay distinguishable on yellow (clock) and red (memory) nodes.

## D-024 · Compile like `dtc -@` when the DTB was built that way
- **Status:** Accepted · 2026-10-22. Extends D-013.
- **Decision:**
  - The compiler has a `-@` mode, which emits `__symbols__`, keeps labelled `/omit-if-no-ref/` nodes, and assigns phandles to all labelled nodes.
  - Annotation uses it whenever the DTB being viewed contains `__symbols__`.
  - The kernel golden test checks both modes.
- **Why:** A DTB built with `-@` (common for boards that take overlays) showed ~430 false "not in source" pin groups. `dtc -@` keeps labelled omit-nodes, and a plain compile drops them. Matching that behaviour exactly also turned up two more `dtc` details: merged labels are prepended, and labels deleted by `/delete-node/` still count towards phandle allocation.

## D-025 · Desktop shell details
- **Status:** Accepted · 2026-10-22. Implements D-002/D-003 (M3).
- **Decision:**
  - **Tauri 2.12**, the current stable; 3.0 is still alpha.
  - **File contents reach the UI as one binary message**, not JSON.
  - **Source folders are watched** and reload automatically on save. The roadmap had this in M4; it moved into M3 because folder sources already existed.
  - **The app takes command-line arguments** (`timber FILE… --source DIR…`), plus `--smoke`/`--smoke-watch` modes that print what loaded and exit.
  - **The folder rules moved into `timber_core::folder`**, so the browser walk and the native walk can't drift apart.
  - **SSH** shows "arrives in milestone M5" in the desktop app until then.
- **Why:**
  - Binary transfer keeps a kernel-sized folder fast. The full smoke test (kernel tree read, 3,733 boards indexed, DTB matched and compared) runs in under 3 seconds.
  - The arguments are useful in their own right (open from a terminal or file manager), and they make the real desktop app testable without driving native dialogs.
- **Not automatically tested:** the native open/save dialogs themselves. They need a quick manual check on each OS.

## D-026 · Open in editor: one generic command template
- **Status:** Accepted · 2026-10-22. Supersedes D-008.
- **Decision:** No per-editor detection or hard-coded terminals.
  - **Settings has an "Editor command" template** with `{file}`, `{line}` and `{col}` placeholders, run directly (no shell). For example: `code -g {file}:{line}:{col}`, or `kitty -e nvim +{line} {file}`.
  - **With no template**, the file opens with the OS default application: `xdg-open`, `open`, or `start`.
  - **Examples for common editors and terminals** are in `docs/EDITORS.md`.
  - **The web build** shows "Open in editor" greyed out.
- **Why:** Generic and documented beats hard-coded editor support. A template covers any editor/terminal combination without Timber having to guess.

## D-027 · Overlays attach in two places
- **Status:** Accepted · 2026-10-22. Refines D-009.
- **Decision:** There are two independent overlay lists.
  1. **"Overlays", under Tree shown:** applied to what's displayed (a DTB or a board from sources). This shows a tree as U-Boot would after applying `.dtbo`s.
  2. **"Overlays applied at boot", under a DTB's source board:** applied to the compiled source board before comparing. Use it when the device's DTB already had overlays applied, so the overlay changes don't show as differences.

  Composite boards from the Makefiles (`board-dtbs := base.dtb x.dtbo`) fill list 1 when shown.

## D-028 · A changed host key can be re-trusted from the warning
- **Status:** Accepted · 2026-10-22. Supersedes D-007's "hard stop; remove in Settings".
- **Decision:**
  - A changed host key still stops the connection.
  - The warning shows the old and new SHA-256 fingerprints and offers **"Device was reflashed: trust the new key"**. That replaces the entry in Timber's `known_hosts`.
  - Entries from `~/.ssh/known_hosts` are never modified. A changed key there is overridden by Timber's own entry.
- **Why:** Dev boards get reflashed constantly, and each reflash makes a new host key. Clearing it in Settings every time would just be friction, while showing both fingerprints keeps it a deliberate choice.

## D-029 · "Extra options" for connections, OpenSSH style
- **Status:** Accepted · 2026-10-22
- **Decision:** The connect dialog has an **Extra options** field for OpenSSH-style options.
  - **Supported:**
    - `-J host` / `-o ProxyJump=host`: implemented as `ssh -W %h:%p host` through your system `ssh`, so the jump host uses your normal keys, agent and config
    - `-o ProxyCommand=cmd`, with `%h`, `%p` and `%r`
    - `-p`, `-l`, `-i`, and `-o Port/User/IdentityFile/ConnectTimeout`
  - **Anything else** is reported as unsupported.
  - **`ProxyJump`/`ProxyCommand` in `~/.ssh/config`** work the same way.
- **Why:** Reaching devices often needs extra connection options, such as a jump host. Timber's SSH client is russh, not the `ssh` binary, so the options are interpreted rather than passed through. A proxy command covers jump hosts and anything more unusual.

## D-030 · The device's kernel config is offered, never applied silently
- **Status:** Accepted · 2026-10-22
- **Decision:** After connecting, if the device has `/proc/config.gz`, Timber always asks: "Use this device's kernel config?"
- **Why:** A config silently replacing the one the user chose would be surprising.

## D-031 · Live devices: Refresh and auto-refresh
- **Status:** Accepted · 2026-10-22
- **Decision:**
  - The SSH connection stays open while a live tree is shown.
  - **Refresh** re-reads the device. **Auto-refresh** does it every 5 s / 10 s / 30 s / 60 s (off by default).
  - The view is only rebuilt when the device's tree actually changed, keeping the web as it is.
  - Switching to another tree disconnects.

## D-032 · One comparison: "from source" by default, replaceable
- **Status:** Accepted · 2026-10-23. Generalises D-023.
- **Decision:**
  - The tree shown (A) is compared with one other tree (B). When a DTB is linked to a source board, B is that board by default ("differences from source").
  - **Compare with…** replaces B with another DTB, a board from the sources, or a snapshot of a live device. **Back to source** returns to the default.
  - The choice stays when the tree shown changes, so a series of DTBs can be checked against one reference.
  - Everything that shows differences (markers, pills, the toolbar count, the panel) uses whichever B is active.
- **Why:** One concept of differences, with "from source" as the default, is easier to follow. Two diff systems on screen at once would compete for the same markers.

## D-033 · Nodes only in B are drawn as ghosts
- **Status:** Accepted · 2026-10-23
- **Decision:**
  - Nodes that exist only in B are grafted onto the web as dashed **ghost** nodes, where they would sit in A. They can be added, searched and selected like other nodes.
  - Ghosts carry no properties of their own; the panel shows B's.
  - Ghosts are never exported to `.dts`, and the node count excludes them.
- **Why:** A removed subtree is a difference too, and it should be visible in place rather than only in a list.

## D-034 · Live snapshots, and comparing with the previous read
- **Status:** Accepted · 2026-10-23
- **Decision:**
  - **Take snapshot** on the live bar freezes the device's current tree and starts comparing with it, so later refreshes show what changed since (loading a module, applying an overlay at runtime).
  - Snapshots stay listed under **Compare with** for the session.
  - When a refresh finds the tree changed, the notice offers **Compare with previous**.
- **Why:** Before/after on a running board is the main reason to diff live trees.

## D-035 · The differences summary copies as Markdown
- **Status:** Accepted · 2026-10-23
- **Decision:** The summary lists changed nodes (with a table of differing properties), nodes only in A, and nodes only in B. **Copy as Markdown** puts it on the clipboard.
- **Why:** Markdown pastes into bug trackers, pull requests and chat, and still reads as plain text.

## D-036 · Cached UI, checked for newer builds
- **Status:** Accepted · 2026-10-23
- **Decision:**
  - **Caching:** build files carry a content hash in their names and are cached for good. The page (`index.html`) is cached but checked with the server on every load (`Cache-Control: no-cache`). `trunk serve` can only send one header, so in dev every file is checked; an unchanged one is a 304.
  - **The app checks itself:** it compares the wasm it's running with the one the server's page references now.
    - **Desktop, dev mode** (UI from `trunk serve`): reloads straight away, once per new build.
    - **Desktop, release:** the UI is inside the binary, so there's nothing to check.
    - **Web:** checks on load, when the window regains focus, and every 15 minutes. A newer build shows "A new version of Timber is available" with **Reload** and **Later**. **Later** leaves a small **Update available** badge in the top left and stops checking until the next load.
- **Why:** Caching should keep loads fast without ever running an old build. The desktop webview had kept serving an old build from its cache. Reloading the web build loses open files, which a browser can't re-read without asking, so it asks rather than forcing it.

## D-037 · CI on Linux and Windows, private repo
- **Status:** Accepted · 2026-10-23. The repo going public (D-040) removes the minutes limit; the rest stands.
- **Decision:**
  - The repo stays private for now.
  - Every push to `main` and every pull request runs format, clippy and `cargo test` on Ubuntu and Windows, plus the Playwright suite on Ubuntu with the kernel-backed tests.
  - The kernel is a sparse, shallow checkout of a pinned tag (`v7.2`), cached between runs. Nothing from it is committed (D-014).
  - The full golden comparison runs weekly and on demand.
  - No macOS jobs.
- **Why:** On a private repo, Actions minutes are limited (Windows counts 2×, macOS 10×). The golden run takes minutes per architecture, so it doesn't belong on every push.

## D-038 · Releases: Linux and Windows, unsigned, drafts
- **Status:** Accepted · 2026-10-23
- **Decision:**
  - Pushing a tag `vX.Y.Z` builds Linux x86_64 (AppImage, .deb) and Windows (.msi, NSIS .exe) into a **draft** GitHub Release, after CI passes. The tag must match the app's version.
  - The builds are unsigned. No macOS builds and no arm64 builds for now.
  - No in-app updater for now.
- **Why:** Signing needs paid certificates, and unsigned builds only cost a warning on first run. Drafts allow a check before a release is visible. macOS and arm64 builds wait until someone asks for them.

## D-039 · The web build is hosted on Cloudflare Workers (static assets)
- **Status:** Accepted · 2026-10-23
- **Decision:**
  - Each release tag (and the manual **Deploy web** workflow) runs `trunk build --release` and `wrangler deploy`. `wrangler.jsonc` describes a Worker with static assets and no script; the first deploy creates it.
  - It needs the secrets `CLOUDFLARE_API_TOKEN` (the "Edit Cloudflare Workers" template) and `CLOUDFLARE_ACCOUNT_ID`. The Worker's name comes from the repository variable `CLOUDFLARE_WORKER_NAME` (default `timber`).
  - Caching (D-036): Workers already serves assets as "cache, revalidate every time", which suits the page. `_headers` caches the hashed build files for a year as immutable. `.assetsignore` keeps trunk's lock file out.
  - Workers limits a single asset to 25 MiB. The release wasm is about 1.5 MB, but a debug build (about 48 MB) can't be deployed.
- **Why:** Workers static assets is Cloudflare's current path for static sites; Pages is no longer where new features go. Unlike GitHub Pages, it supports custom headers and works with a private repo.

## D-040 · Open source under MIT
- **Status:** Accepted · 2026-10-23
- **Decision:**
  - Timber is published under the MIT licence (`LICENSE`; `license = "MIT"` for every crate, the UI tests and the desktop bundle).
  - Before publishing, the history was checked: no keys, tokens, local paths or large files. The commit identity is a coding address, in metadata only.
  - Vulnerabilities are reported privately through GitHub (`SECURITY.md`).
  - macOS builds still only if asked for.
- **Why:** People will open confidential BSPs and device trees in it. Being able to read the source, build it themselves and host it internally is what makes that trustworthy. Timber isn't sold, so a permissive licence gets the most use. The test fixtures were written for Timber, and no kernel sources are included (D-014).

## D-041 · A strict Content-Security-Policy
- **Status:** Accepted · 2026-10-23
- **Decision:**
  - A post-build step (`crates/timber-csp`, run by trunk) writes a CSP `<meta>` into the built page:
    - `default-src 'none'`
    - `connect-src 'self'`
    - `img-src 'self' data: blob:`
    - `form-action 'none'`
    - `base-uri 'none'`
    - `style-src 'self' 'unsafe-inline'` (Leptos sets style attributes)
    - `script-src 'self' 'wasm-unsafe-eval'` plus the SHA-256 hash of trunk's inline startup script, which changes with each build.
  - Under `trunk serve`, the live-reload script gets `'unsafe-inline'`, and the local WebSocket is allowed. Trunk fills that script's address in as it serves the page, so it can't be hashed in advance.
  - The desktop build (Tauri sets `TAURI_ENV_PLATFORM`) also allows Tauri's IPC: `ipc:` and `http://ipc.localhost`.
  - Cloudflare also sends `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer` (`_headers`); `frame-ancestors` only works as a header.
  - `tests/ui/specs/csp.spec.js` checks that fetch, images, beacons, WebSockets and forms to other origins are blocked. Every other spec runs under the policy too, and a violation fails it.
- **Why:** "Nothing is uploaded" becomes something the browser enforces, and anyone can check it from the page, without reading the source. A meta tag works everywhere the page runs (Cloudflare, the desktop app, the test server); a header would only cover one host. A CSP can't stop the page from navigating itself to another site, so it narrows the ways out rather than closing every one. Code review covers the rest.

## D-042 · SSH on the web build offers the desktop download
- **Status:** Accepted · 2026-10-25
- **Decision:**
  - On the web build, **SSH** and *Connect to a device…* open a "Get the desktop app" dialog instead of a toast. It says why SSH needs the desktop app and links to `<repository>/releases/latest` in a new tab. The URL comes from the workspace's `repository` field.
  - The SSH button is no longer `aria-disabled`, since it now does something; it keeps the dimmed look and the "Desktop" badge.
- **Why:** A toast says no and leaves people stuck; the dialog shows them where to get the app. GitHub's `/releases/latest` always redirects to the newest published release, so the link never needs updating and the page doesn't fetch anything (`connect-src 'self'` stays, D-041). Following a link is navigation, which the CSP doesn't cover.
- **Rejected:** asking the GitHub API for the release's file links, which would need `connect-src api.github.com` and pick a file per platform; a draft or private release isn't visible either way.

## D-043 · `timber-core` compiles with a build's own include directories
- **Status:** Accepted · 2026-12-16
- **Decision:**
  - `dts::Options::include_dirs` names the directories to search, in order, like `cpp -I`. With it nothing else is tried, and the files of the `Vfs` aren't listed, so a `Vfs` can read from disk on demand.
  - The app doesn't set it and resolves includes as before (DESIGN §5.2).
  - `__TIMESTAMP__`, `__DATE__` and `__TIME__` are defined as the text GCC uses when it can't tell the time (`"??? ??? ?? ??:??:?? ????"`). A caller's define replaces it.
- **Why:**
  - [sous-chef](https://github.com/yudjinn/sous-chef) uses `timber-core` for the device trees of a Yocto build. It knows the exact directories, and an include that the build wouldn't find has to be an error there, not a guess.
  - BeagleBoard's overlays contain `__TIMESTAMP__`, which was an error before. A real time would make the same source compile to a different tree each time.
- **Rejected:** a separate repository for the parser. `timber-core` is already a crate with no dependencies, and Cargo builds only that crate for a git dependency.
