## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/gridline_helper.ts`
- Purpose: central tick-generation utility for timeline-like views. It maps a minimum desired step size to a predefined tick pattern and emits major/medium/minor ticks over a `TimeSpan`.
- Important symbols/config: `patterns` covers fixed nanosecond-to-day scales; `getPattern(minPatternSize)` picks the first acceptable pattern; `TickType`, `Tick`, `MIN_PX_PER_STEP`, `getMaxMajorTicks(width)`, and `generateTicks(...)` are the public API.
- Dependencies/integration: relies on `../../base/time` for bigint time math and `assertTrue` for input validation. Reused by axis, minimap, notes, selection, tickmark, and track grid rendering.
- Risks/study notes: `generateTicks` computes `minStepSize` via `Number(timeSpan.duration)`, which can lose precision for very large bigint durations. Pattern coverage is finite; out-of-range requests throw. Pattern strings are developer-maintained and malformed characters fail at runtime.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/gridline_helper_unittest.ts`
- Purpose: sanity coverage for pattern selection and tick emission.
- Important checks: validates representative `getPattern` thresholds, verifies `generateTicks` at origin, shifted spans, and large nanosecond spans, and asserts errors for zero-duration spans and zero tick counts.
- Dependencies/integration: exercises the public helpers against `Time`/`TimeSpan`; this is the main executable spec for tick behavior.
- Risks/study notes: tests cover happy-path structure well but do not probe precision loss on very large durations, custom offsets passed explicitly, or invalid pattern strings.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/index.ts`
- Purpose: plugin entrypoint for the main timeline page. It registers settings/feature flags, the `/viewer` page, and the sidebar link.
- Important symbols/config: `TimelinePlugin.id`, `minimapFlag`, track height setting registration via `TRACK_MIN_HEIGHT_SETTING`, shell width clamp constants, and `TimelinePage` with minimap/header/track tree composition.
- Dependencies/integration: ties together Mithril components (`TabPanel`, `TimelineHeader`, `TrackTreeView`, `Minimap`), global app settings/feature flags, workspace state, and `KeyboardNavigationHandler` for WASD pan/zoom.
- Risks/study notes: page state such as `timelineBounds` and `pinnedTracksHeight` is local to the component; pinned resize logic queries DOM directly and assumes the element exists. Track-shell resizing mutates global CSS constants and schedules full redraws.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/minimap.scss`
- Purpose: styling for the timeline overview/minimap, especially selection overlays and draggable brushes.
- Important symbols/config: local Sass vars `$minimap-height` and `$header-height`; classes `pf-minimap__shade`, `__selection-area`, `__drag-handle`, `__brush`, `__brush-line`, and `__brush-handlebar`.
- Dependencies/integration: consumed by `minimap.ts` and imported through `styles.scss`; uses CSS custom properties for theme colors.
- Risks/study notes: layout depends on fixed header/minimap heights matching `minimap.ts` constants. Z-index comments indicate coupling with `VirtualOverlayCanvas` stacking.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/minimap.ts`
- Purpose: renders the trace minimap: top tick labels, aggregated per-row load bands, visible-window shading, and draggable selection brushes.
- Important symbols/config: `HEADER_HEIGHT_PX`, `HANDLE_SIZE_PX`, `Minimap`, `renderBrushes`, `renderCanvas`, `renderTimestamp`, and small Mithril components `SelectionArea`, `DragHandle`, `Brush`.
- Dependencies/integration: uses `VirtualOverlayCanvas`, `TimeScale`, `HighPrecisionTimeSpan`, timeline state (`visibleWindow`, `moveStart`, `moveEnd`, `pan`, `setVisibleWindow`), trace minimap data, and gridline helpers.
- Risks/study notes: `renderBrushes` imperatively `m.render`s into a DOM ref on each canvas redraw, so DOM/canvas synchronization is intentional but stateful. Only major ticks get labels. `renderTimecode` currently draws a single line despite the comment mentioning two-line formatting.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/note_editor.ts`
- Purpose: details-side editor for an existing note selection.
- Important symbols/config: `getStartTimestamp` handles `DEFAULT` vs `SPAN`; `NoteEditor` renders timestamp, mutable text, color picker, and remove button.
- Dependencies/integration: operates on `trace.notes` and `NoteSelection`; uses shared UI widgets (`DetailsShell`, `Section`, `Tree`, `TextInput`, `Button`, `Timestamp`).
- Risks/study notes: text input intentionally sets DOM value in `oncreate` instead of binding `value` because frequent rerenders would clobber editing. Unknown note kinds are guarded by `assertUnreachable`.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/notes_panel.ts`
- Purpose: header subpanel for note markers, note previews, and click-to-create/select note interactions.
- Important symbols/config: flag glyph constants, `toSummary`, `NotesPanel.height = 20`, `drawAreaMarker`, `drawFlag`, `hitTestNote`, and hover/click handlers that update `hoveredNoteTimestamp`.
- Dependencies/integration: depends on `TimelineToolbar`, `TimeScale`, `raf`, `trace.notes`, `trace.selection`, timeline hovered-preview state, and gridline helpers for major vertical guides.
- Risks/study notes: drag-vs-click debouncing is very simple (`mouseDragging` boolean) and may be sensitive to event ordering. Span-note visibility logic ignores the case where viewport is fully inside the span, which is called out by TODO.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/search_overview_track.ts`
- Purpose: overlays compact search-hit density markers on the timeline.
- Important symbols/config: `SearchSummary` typed arrays, lazy `initialize()` creating helper virtual tables, `update()` SQL pipeline, `maybeUpdate()` cache keys (`previousResolution`, `previousSpan`, `previousSearchGeneration`), and final highlight rendering.
- Dependencies/integration: uses `TraceImpl.engine`, `createVirtualTable`, `escapeSearchQuery`, resolution calculation, search manager state, and `AsyncLimiter` to serialize updates.
- Risks/study notes: it drops/recreates `search_summary_window` on every refresh, explicitly called out as a hack. If no `utid` matches, `utids.join(',')` can produce an empty `IN ()` clause depending on SQL engine tolerance. Rendering ignores `count` intensity and paints all summary bins with a flat highlight color.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/styles.scss`
- Purpose: aggregate stylesheet entrypoint for the timeline plugin.
- Important symbols/config: imports `timeline_page.scss`, `timeline_toolbar.scss`, and `minimap.scss`.
- Dependencies/integration: pulled by the plugin entrypoint so all timeline-related styles are bundled together.
- Risks/study notes: no logic; its role is bundling order.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/tab_panel.ts`
- Purpose: wraps timeline main content in a drawer panel with persistent and dynamic tabs.
- Important symbols/config: `TabPanelAttrs`, `CurrentSelection` permanent tab, dynamic tabs from `trace.tabs.resolveTabs`, and dropdown menu for non-ephemeral tabs.
- Dependencies/integration: connects timeline page content to `DrawerPanel`, tab manager state (`openTabsUri`, `currentTabUri`, visibility), and popup menu widgets.
- Risks/study notes: missing tabs degrade to “Tab does not exist” rather than throwing. Menu entries are only built from `trace.tabs.tabs` where `isEphemeral === false`.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/tickmark_panel.ts`
- Purpose: very small header strip combining major tick lines with search overview markers.
- Important symbols/config: `TickmarkPanel.height = 5`, `trackTraceMap` `WeakMap` cache, and `renderTrack`.
- Dependencies/integration: shares `SearchOverviewTrack` per `TraceImpl` lifetime, uses gridline helpers and `TimeScale`, and is mounted by `TimelineHeader`.
- Risks/study notes: cache design avoids recreating expensive search overview state when switching pages, but disposal is tied to `TraceImpl` GC rather than panel teardown.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/time_axis_panel.ts`
- Purpose: top timeline header axis showing trace start/duration and major tick labels in the active timestamp format.
- Important symbols/config: `height = 22`, `formatStart()` branches on `TimestampFormat`, `renderOffsetTimestamp`, `renderPanel`, `renderRawTimestamp`, and `renderTimecode`.
- Dependencies/integration: uses `trace.traceInfo`, `trace.timeline`, `TimeScale`, `formatDuration`, theme constants, and gridline helpers.
- Risks/study notes: mixed font sizing in `renderTimecode` appears intentional for two-line labels. Default branch throws on unknown timestamp formats; unlike some other files it uses a manual `never` error instead of `assertUnreachable`.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/time_selection_panel.ts`
- Purpose: header subpanel for current hover timestamp, selected spans, instant-event markers, and selected span notes.
- Important symbols/config: helper drawers `drawHBar`, `drawIBar`, `drawMarker`; `TimeSelectionPanel.renderPanel`, `renderHover`, `renderSpan`, `renderInstantEvent`, `stringifyTimestamp`.
- Dependencies/integration: reads `trace.timeline.selectedSpan`, current selection kinds (`area`, `track_event`, note), hover cursor time, and timestamp formatting settings.
- Risks/study notes: hover labels outside the visible bounds show relative distance arrows rather than absolute timestamps. `drawIBar` uses `bounds.width` in a fillRect height slot, which works only because the panel is short and square-ish enough; worth rechecking if refactoring.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_header.ts`
- Purpose: composite timeline header that stacks axis/selection/notes/tickmark panels and wires pointer-wheel interactions over the whole header area.
- Important symbols/config: `TimelineHeaderAttrs`, local `Panel` interface, fixed panel list (`TimeAxisPanel`, `TimeSelectionPanel`, `NotesPanel`, `TickmarkPanel`), and `drawCanvas()` interaction setup.
- Dependencies/integration: built on `VirtualOverlayCanvas`, `ZonedInteractionHandler`, `TimeScale`, shared timeline interactions, and selection APIs.
- Risks/study notes: `onTimelineBoundsChange` uses header canvas width to report the usable timeline rect to the parent for keyboard zoom/pan anchoring. Area selection is defined both here and in the track tree; semantics are similar but independent.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_interactions.ts`
- Purpose: reusable `ZonedInteractionHandler` zone factories for shift-drag panning and mouse-wheel navigation.
- Important symbols/config: `WHEEL_ZOOM_SPEED`, `shiftDragPanInteraction`, and `wheelNavigationInteraction`.
- Dependencies/integration: parameterized by `TraceImpl`, `Rect2D`, and `TimeScale`; reused by both header and track canvas.
- Risks/study notes: wheel zoom only happens with `ctrlKey`; vertical wheel without Ctrl is ignored rather than zooming by default. Horizontal-vs-vertical behavior is chosen by absolute delta comparison.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_page.scss`
- Purpose: main layout/styling for the timeline page, header, pinned-track area, scrolling track tree, toolbar, and some auxiliary widgets.
- Important symbols/config: `.pf-timeline-page` flex layout, `__timeline`, `__overview`, `__header`, `__pinned-track-tree`, `__scrolling-track-tree`, toolbar width using `--track-shell-width`, and small styles for tooltips/filter UI.
- Dependencies/integration: consumed by the plugin entrypoint; layout matches DOM structure in `index.ts`, `track_tree_view.ts`, and `timeline_toolbar.ts`.
- Risks/study notes: header uses a pseudo-element with scroll gutter to align with scrolling content. Several stacking/isolation rules exist to keep high-z overlays contained.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_toolbar.scss`
- Purpose: visual styles for the track toolbar and bulk-selection controls.
- Important symbols/config: `.pf-timeline-toolbar`, `__bulk`, `__multiselect-pill`, `__bulk-callout`.
- Dependencies/integration: used by `timeline_toolbar.ts`; relies on CSS variables for theme colors.
- Risks/study notes: mostly cosmetic, but the width again assumes `--track-shell-width` stays in sync with JS `TRACK_SHELL_WIDTH`.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_toolbar.ts`
- Purpose: toolbar for workspace operations, track expansion/collapse, pin cleanup, filtering, area-selection bulk actions, and workspace management.
- Important symbols/config: `TimelineToolbar`, track-filter popup, workspace menu, bulk area-selection menu, `copySelectedToWorkspace`, and `renderBulkSettingsMenu`.
- Dependencies/integration: touches many trace subsystems: workspaces, track filters, omnibox prompts, selection state, renderer-provided track settings, and menu/popup widgets.
- Risks/study notes: filter updates mutate shared filter state directly. Bulk settings only appear when all selected tracks expose the same setting descriptor. Copy-to-workspace clones nodes from the current workspace tree, not renderer instances.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/track_tree_view.ts`
- Purpose: the main track tree/timeline canvas host. It renders hierarchical track shells in the DOM, draws grid/tracks/overlays on the virtual canvas, and owns high-level timeline interactions including area selection and snapping.
- Important symbols/config: feature flags `virtualTrackScrolling` and `webglRendering`; `cssColorToRgba` cache; `TrackTreeViewAttrs`; DOM/canvas split in `view`; interaction update logic; helpers `findTrackAtY`, `findTracksInRect`, `InProgressAreaSelection`, `InProgressHandleDrag`.
- Dependencies/integration: central integration point for `TrackView`, `VirtualOverlayCanvas`, `ZonedInteractionHandler`, `renderFlows`, note/selection/timeline state, overlays, performance stats, and renderer/WebGL APIs.
- Risks/study notes: virtual scrolling deliberately redraws Mithril when the floating canvas rect changes. Snap-to-track depends on renderer-provided `getSnapPoint`. Gridlines are rendered through the slice shader as thin rectangles, which is efficient but couples grid drawing to renderer behavior.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/track_view.ts`
- Purpose: per-track adapter that renders a `TrackShell` plus delegates canvas drawing to the underlying track renderer.
- Important symbols/config: `TRACK_MIN_HEIGHT_SETTING`, `getTrackHeight`, `TrackView`, `renderDOM`, `drawCanvas`, area-selection highlighting, perf-stat overlay, and `TrackPopupMenu`.
- Dependencies/integration: bridges workspace `TrackNode`, track manager wrappers, renderer datasets/settings/tooltips, `TrackShell`, workspaces, selection, modal helpers, and time scaling.
- Risks/study notes: summary tracks skip data drawing when expanded. Track drag-and-drop reorders via workspace tree operations and reports errors in modal dialogs. Popup details expose renderer SQL query text if available, useful for reverse-engineering data provenance.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/wasd_navigation_handler.ts`
- Purpose: keyboard-driven pan/zoom controller using springy animations.
- Important symbols/config: motion constants (`INITIAL_PAN_STEP_PX`, `INITIAL_ZOOM_STEP`, `SNAP_FACTOR`, `ACCELERATION_PER_MS`, `DEFAULT_ANIMATION_DURATION`), `Pan`/`Zoom` enums, and `KeyboardNavigationHandler`.
- Dependencies/integration: listens on `document.body` and a specific timeline element, uses `KeyMapping`, `Animation`, `currentTargetOffset`, and `elementIsEditable`.
- Risks/study notes: zoom depends on recent mouse X position, so keyboard zoom before mouse movement does nothing. It explicitly guards a Chrome bug where non-`KeyboardEvent` objects can hit the handler.

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.TracklUtils/index.ts`
- Purpose: plugin of timeline/track utility commands and keyboard-layout settings.
- Important symbols/config: plugin settings `dvorakMode` and `azertyMode`; many commands for drawer toggling, track finding/pinning/filtering/copying, note creation, and adjacent-event navigation; helpers for regex/prompt parsing and ancestor-preserving copy.
- Dependencies/integration: deeply tied to `TraceImpl` command registry, omnibox prompts, workspaces, selection APIs, SQL engine/query results, track datasets, and time conversion.
- Risks/study notes: command behavior is powerful and mutable. `getNameOrPathFromArgOrPrompt` has a likely typo in `getName` (`' name'`). Regex-based track matching skips recursion below matching headless nodes to avoid duplicate path matches; that behavior is intentional and documented inline.

## `sources/perfetto/ui/src/engine/index.ts`
- Purpose: web worker entrypoint for the trace processor bridge.
- Important symbols/config: singleton `wasmBridge` and `selfWorker.onmessage` expecting `{port, wasmModule}`.
- Dependencies/integration: frontend initializes the worker once, sharing a precompiled wasm module and a `MessagePort`; all later RPC bytes flow through the port managed by `WasmBridge`.
- Risks/study notes: worker bootstrap is intentionally minimal; message shape is assumed rather than runtime-validated.

## `sources/perfetto/ui/src/engine/wasm_bridge.ts`
- Purpose: JS-side bridge between worker messages and the Trace Processor wasm module.
- Important symbols/config: `REQ_BUF_SIZE = 32 MiB`, `initialize`, `onMessage`, `onReply`, stderr ring buffer, memory32/memory64 handling, and `wasmPtrCast`.
- Dependencies/integration: depends on generated wasm module wrappers (`TraceProcessor32/64`), `memory64Supported`, `MessagePort`, and specific exported C functions (`trace_processor_rpc_init`, `trace_processor_on_rpc_request`).
- Risks/study notes: request fragmentation is manual and essential for large RPC payloads. Error handling appends recent stderr for debugging. `wasmPtrCast` documents the signedness pitfall for 32-bit pointers crossing wasm/JS boundaries.

## `sources/perfetto/ui/src/engine_bench/bench.html`
- Purpose: standalone benchmark page shell for engine startup measurements.
- Important symbols/config: UI controls for `n`, `warmup`, cold-cache mode, status/results/log containers, and script include for `engine_bench_bundle.js`.
- Dependencies/integration: paired with `engine_bench/index.ts`; built only when engine benching is enabled.
- Risks/study notes: benchmark configuration is query-string driven and results are exposed on `window.__benchResults` for Playwright harvesting.

## `sources/perfetto/ui/src/engine_bench/bench.test.ts`
- Purpose: Playwright harness that drives the benchmark page and prints structured results.
- Important symbols/config: env gates `PERFETTO_BENCH`, `PERFETTO_BENCH_N`, `PERFETTO_BENCH_WARMUP`, `PERFETTO_BENCH_COLD`; `BenchResults`/`PhaseStats` types; test timeout 5 minutes.
- Dependencies/integration: requires the benchmark page/assets to exist in the built UI and runs against `/engine_bench.html`.
- Risks/study notes: skipped by default, so regressions in bench plumbing can go unnoticed. The assertion only checks sample count; interpretation of summary values is left to external consumers.

## `sources/perfetto/ui/src/engine_bench/index.ts`
- Purpose: browser-page benchmark driver that repeatedly spawns workers, optionally shares a precompiled wasm module, and summarizes startup latencies.
- Important symbols/config: `WORKER_URL`, `WASM_URL`, `PHASE_ORDER`, `compiledModulePromise`, `runOne`, `summarise`, `renderTable`, `run`.
- Dependencies/integration: uses `Worker`, `WebAssembly.compileStreaming`, DOM controls from `bench.html`, and expects worker messages shaped as benchmark phase reports.
- Risks/study notes: runs sequentially by design to reduce wasm code-cache contention. Percentile calculation uses floor indexing, so `p95` is a discrete sample, not interpolated. `worker.postMessage` includes `useMemory64`, but the standalone worker currently only consumes `wasmModule`.

## `sources/perfetto/ui/src/engine_bench/worker.ts`
- Purpose: standalone worker used by the engine benchmark to measure `WasmBridge.initialize()` phases.
- Important symbols/config: `tWorkerStart`, `WasmBridge`, local `MessageChannel`, fallback `compileStreaming`, and posted message types `bench-marks` / `bench-error`.
- Dependencies/integration: uses the production `WasmBridge` instead of a mock, so startup measurements include real bridge initialization work.
- Risks/study notes: it never pushes RPC traffic, so it benchmarks initialization only. `useMemory64` is accepted in the message payload but unused in the worker logic.

## `sources/perfetto/ui/src/frontend/android_bug_tool.ts`
- Purpose: loads a trace attachment exposed by the Android Bug Tool Chrome extension and converts it into a `File`.
- Important symbols/config: extension ID constant, message enum, `ConvertObjectUrlResponse`, `TraceFromBuganizer`, and `loadAndroidBugToolInfo()`.
- Dependencies/integration: uses `chrome.runtime.sendMessage`, then `fetch` on returned object URLs, and resolves a deferred promise with issue metadata plus the first attachment.
- Risks/study notes: only the first attachment is surfaced. Callback error paths throw inside the async message callback rather than rejecting `deferred`, which could leave callers hanging depending on runtime behavior.

## `sources/perfetto/ui/src/frontend/animation.ts`
- Purpose: tiny animation wrapper on top of the app RAF scheduler.
- Important symbols/config: `Animation.start(durationMs)`, `stop()`, `startTimeMs`, and private `onAnimationFrame`.
- Dependencies/integration: used by keyboard navigation; delegates frame registration to `raf.startAnimation/stopAnimation`.
- Risks/study notes: `start()` extends an existing animation by moving `endMs`; it does not restart from zero. Completion simply stops scheduling and does not emit a final step at exactly `endMs`.

## `sources/perfetto/ui/src/frontend/css_constants.ts`
- Purpose: JS mirror of theme/layout CSS values for code paths that need runtime constants, including tests where CSS variables are unavailable.
- Important symbols/config: mutable exports like `TRACK_SHELL_WIDTH`, `DEFAULT_DETAILS_CONTENT_HEIGHT`, color/font constants, `setTrackShellWidth`, and `initCssConstants`.
- Dependencies/integration: widely consumed across timeline rendering and UI. `initCssConstants` reads CSS custom properties from computed style and populates JS globals.
- Risks/study notes: defaults are placeholder `hotpink` values until initialized. The regex in `getCssNum` is fragile and includes `!important'` oddly; any CSS formatting drift can break parsing.

## `sources/perfetto/ui/src/frontend/debug.ts`
- Purpose: exposes useful libraries and the app singleton on `window` for debugging.
- Important symbols/config: global declarations for `window.m`, `window.app`, `window.produce`, `window.raf`, `window.z`, and `registerDebugGlobals()`.
- Dependencies/integration: wires Mithril, Immer, the app singleton, RAF scheduler, and Zod into browser devtools.
- Risks/study notes: convenient for interactive debugging, but it deliberately increases global surface area.

## `sources/perfetto/ui/src/frontend/error_dialog.ts`
- Purpose: centralized UI crash/error dialog system with special-case handling for known failure classes.
- Important symbols/config: `maybeShowErrorDialog`, throttling via `MIN_REPORT_PERIOD_MS`, `ErrorDialogComponent`, trace upload flow through `GcsUploader`, and helper dialogs for OOM/WebUSB/ABT/RPC/etc.
- Dependencies/integration: consumes `ErrorDetails`, modals, router, app trace source state, source-map stack rewriting, and theme widgets.
- Risks/study notes: behavior is heavily message-string-based, so upstream text changes can break error classification. Upload flow is internal-user gated and mutates UI state asynchronously via uploader callbacks.

## `sources/perfetto/ui/src/frontend/file_drop_handler.ts`
- Purpose: installs global drag-and-drop handling to open a trace file from the browser window.
- Important symbols/config: `installFileDropHandler()`, module-local `lastDragTarget`, and `dragEventHasFiles`.
- Dependencies/integration: calls `AppImpl.instance.openTraceFromFile(file)` and toggles `document.body.classList` with `filedrag`.
- Risks/study notes: global `window.on*` assignment overrides any prior handlers. Only the first dropped file is used.

## `sources/perfetto/ui/src/frontend/help_modal.scss`
- Purpose: styling for the help modal’s tables and headings.
- Important symbols/config: `.pf-help-modal` nested rules for `table`, `td:first-child`, and `h2`.
- Dependencies/integration: imported by `help_modal.ts`.
- Risks/study notes: purely presentational.

## `sources/perfetto/ui/src/frontend/help_modal.ts`
- Purpose: modal that documents keyboard/mouse controls and registered command hotkeys.
- Important symbols/config: `toggleHelp`, fallback `EnglishQwertyKeyboardLayoutMap`, `KeyMappingsHelp`, and rendering of `HotkeyGlyphs`/`Keycap`.
- Dependencies/integration: uses `nativeKeyboardLayoutMap` when available, falls back on QWERTY mapping, and introspects `AppImpl.instance.commands.getCommands()`.
- Risks/study notes: command table is generated dynamically from default hotkeys, so it reflects current registration state. It treats `SecurityError` as an expected browser limitation for keyboard layout APIs.

## `sources/perfetto/ui/src/frontend/home_page.scss`
- Purpose: styles the landing page, channel selector, quick-start cards, shortcuts, and privacy footer.
- Important symbols/config: `.pf-home-page`, `.pf-channel-select`, per-channel pill states, and shortcut/card layouts.
- Dependencies/integration: consumed by `home_page.ts`; uses theme mixins and CSS variables.
- Risks/study notes: channel selector relies on nth-of-type radio ordering to position the animated pill.

## `sources/perfetto/ui/src/frontend/home_page.ts`
- Purpose: landing page component for opening traces, navigating to recording, viewing shortcuts, switching channels, and toggling dark mode.
- Important symbols/config: `HomePage`, `ChannelSelect`, fallback keyboard layout mapping, and `Hints`.
- Dependencies/integration: connects channel-management helpers, commands/router, settings, theme toggle, assets, keyboard layout API, and shared button/link widgets.
- Risks/study notes: home-page shortcuts mirror `KeyMapping` rather than hardcoded glyphs where layout-sensitive. Channel switching only takes effect after reload, which is surfaced explicitly in the UI.
