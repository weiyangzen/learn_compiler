## `sources/perfetto/ui/src/core/load_trace.ts`
- Purpose: top-level trace loading pipeline. It creates the engine, streams/parses trace data, restores state, runs plugins, sets viewport/minimap, caches the trace, navigates to the initial route, and finally executes startup commands.
- Important symbols/config: `loadTrace`, `createEngine`, `loadTraceIntoEngine`, `getTraceInfo`, `computeVisibleTime`; multiple feature flags feed TraceProcessor config (`cropTrackEvents`, `ingestFtraceInRawTable`, `forceFullSort`, Chrome reliable-range flags). `defineMaxLayoutDepthSqlFunction()` injects a SQL helper into the engine.
- Dependencies/integration: bridges `AppImpl`, `Engine`/`EngineBase`, `HttpRpcEngine` vs `WasmEngineProxy`, `TraceStream` implementations, plugin lifecycle, state serialization, router, cache manager, omnibox status, and modal UI. `TraceImpl` is constructed only after trace metadata is queried.
- Risks/study notes: startup command ordering is explicitly critical: URL commands before settings commands. HTTP RPC mode has a special “already loaded” path (`restoreInitialTables`). `computeVisibleTime()` comment says “move start to first ftrace event” but uses `Time.min(ftraceBounds.start, visibleEnd)`, which only guarantees not passing the end; worth verifying intended behavior. Multi-trace cache UUID generation is a temporary client-side workaround via `sha1(sortedUuids.join(';'))`.

## `sources/perfetto/ui/src/core/local_storage.ts`
- Purpose: tiny `Storage` adapter over browser `localStorage`.
- Important symbols/config: `LocalStorage.load()` parses JSON under one key and falls back to `{}` on parse/type failure; `save()` stringifies the whole object.
- Dependencies/integration: used by higher-level managers such as settings storage through the `Storage` interface.
- Risks/study notes: no schema/version handling here; all validation must happen above. Parse failures are silently discarded.

## `sources/perfetto/ui/src/core/metatracing.ts`
- Purpose: UI-side metatrace recorder and exporter for Perfetto-format metatrace packets.
- Important symbols/config: feature flags `alwaysOnMetatracing` and `detailedMetatracing`; `enableMetatracing`, `disableMetatracingAndGetTrace`, `traceEvent`, `traceEventBegin/End`, `flattenArgs`. `MetatraceTrackId` reserves track ids for JS main thread and omnibox status.
- Dependencies/integration: depends on generated `protos` and `protobufjs/minimal`; `load_trace.ts` enables engine metatracing based on this module’s global state.
- Risks/study notes: global mutable state (`enabledCategories`, `traceEvents`) means session-wide behavior. Buffer is capped by shifting old entries, which is O(n). `flattenArgs` emits `''` as the key for scalar root values.

## `sources/perfetto/ui/src/core/metatracing_unittest.ts`
- Purpose: unit coverage for `flattenArgs()`.
- Important symbols/config: tests nested objects, scalars, arrays, and arrays of objects.
- Dependencies/integration: validates argument-shaping used by metatracing helpers.
- Risks/study notes: tests only flattening, not trace packet encoding or metatrace enable/disable flows.

## `sources/perfetto/ui/src/core/minimap_manager.ts`
- Purpose: selects a minimap content provider and loads minimap rows for the full trace span.
- Important symbols/config: `MinimapManagerImpl.registerContentProvider()`, `getContentProvider()`, `load()`. Providers are priority-sorted descending.
- Dependencies/integration: uses `HighPrecisionTimeSpan` and `calculateResolution(timeSpan, 100)` before calling `provider.getData(...)`. `load_trace.ts` invokes `trace.minimap.load(...)`.
- Risks/study notes: only the highest-priority provider is used; no fallback if that provider fails or returns poor data. `rows` is overwritten wholesale.

## `sources/perfetto/ui/src/core/note_manager.ts`
- Purpose: in-memory CRUD for point notes and span notes.
- Important symbols/config: `addNote`, `addSpanNote`, `changeNote`, `removeNote`, `notes` map; ids default to `note_N`; colors default via `randomColor()`.
- Dependencies/integration: `TraceImpl` wires `onNoteDeleted` back into `SelectionManager` so deleting a selected note clears selection.
- Risks/study notes: no persistence here; persistence is handled by state serialization. `_lastNodeId` is monotonic only within one manager instance, so restored notes with custom ids do not update the counter.

## `sources/perfetto/ui/src/core/omnibox_manager.ts`
- Purpose: central state machine for the omnibox: search, command entry, prompts, and plugin-registered modes.
- Important symbols/config: `OmniboxMode`, prompt overloads, `showStatusMessage`, `disablePrompts`, `registerMode`, `activateRegisteredMode`. Prompt resolution is always via `_pendingPrompt.resolve(...)`, including rejection as `undefined`.
- Dependencies/integration: uses `DisposableStack` for reversible state, `raf.scheduleFullRedraw()` for timed status expiry, and exposes state consumed by UI renderers.
- Risks/study notes: `showStatusMessage` replaces the entire message container so older timers only clear their own container, which avoids clobbering newer messages. Registered mode triggers must be one character. `disablePrompts()` is used during startup command execution to suppress interactive prompts.

## `sources/perfetto/ui/src/core/page_manager.ts`
- Purpose: page registry and renderer keyed by router page paths, with page retention across navigation.
- Important symbols/config: `registerPage`, `renderPageForCurrentRoute`, `renderPageForRoute`; `previousPages` stores previously visited page/subpage pairs and renders them via `Gate`.
- Dependencies/integration: integrates `Router`, Mithril, `Registry`, and `Analytics`. `TraceImpl`/plugins can register pages through proxies.
- Risks/study notes: inactive pages stay mounted to preserve DOM state, which is good for scroll retention but can retain stale/heavy page state. Analytics logging is deferred with `setTimeout(..., 0)`.

## `sources/perfetto/ui/src/core/perf_manager.scss`
- Purpose: styling for the in-app performance stats overlay.
- Important symbols/config: `.pf-perf-stats` fixed panel, internal button/table styling, close button positioning.
- Dependencies/integration: paired with `perf_manager.ts`.
- Risks/study notes: fixed width (`600px`) and high `z-index` are explicit UI tradeoffs; likely desktop-oriented.

## `sources/perfetto/ui/src/core/perf_manager.ts`
- Purpose: toggles and renders the performance overlay, including RAF scheduler stats and per-container perf stats.
- Important symbols/config: `PerfManager.enabled`, `addContainer`, `renderPerfStats`, internal `PerfStatsUi`.
- Dependencies/integration: enables stats on the global `raf` scheduler and any registered `PerfStatsContainer`; uses Mithril and shared button/icon widgets.
- Risks/study notes: setter always calls `raf.setPerfStatsEnabled(true)` even when disabling, which looks suspicious because the passed `enabled` value is ignored for RAF stats. Overlay rendering is self-managed with its own `requestAnimationFrame` loop.

## `sources/perfetto/ui/src/core/perf_stats.ts`
- Purpose: rolling performance-stat accumulator plus common interface for perf-aware containers.
- Important symbols/config: `PerfStatsContainer`, `PerfStats.addValue`, getters for `mean`, `bufferMean`, `last`, `bufferSize`; `runningStatStr`.
- Dependencies/integration: used by `RafScheduler`, `PerfManager`, and any container exposing perf metrics.
- Risks/study notes: `bufferMean` divides by `buffer.length`; callers should avoid empty-buffer reads if `NaN` is undesirable.

## `sources/perfetto/ui/src/core/perf_stats_unittest.ts`
- Purpose: verifies `PerfStats` buffer size and moving-average behavior.
- Important symbols/config: tests before and after ring-buffer saturation.
- Dependencies/integration: covers only numeric accumulation logic.
- Risks/study notes: no coverage for `runningStatStr()` or empty-buffer behavior.

## `sources/perfetto/ui/src/core/plugin_manager.ts`
- Purpose: plugin registry, enablement, activation ordering, trace-load instantiation, and plugin-scoped proxying.
- Important symbols/config: `PluginWrapper`, `registerPlugin`, `activatePlugins`, `onTraceLoad`, `sortPluginsTopologically`, proxy helpers (`createAppProxy`, `createTraceProxy`, `createPagesProxy`, `createSettingsProxy`).
- Dependencies/integration: ties together feature flags, plugin dependencies, `AppImpl`/`TraceImpl`, pages/settings/tracks registration, route args, and trace opener args.
- Risks/study notes: topological sort detects dependency cycles via `visiting`. `activatePlugins()` only activates enabled/overridden plugins, but dependency traversal pulls required wrappers regardless of explicit flag state, matching the “transitively active” comment. Route arg extraction uses a regex built from `pluginId` without escaping regex metacharacters.

## `sources/perfetto/ui/src/core/raf_scheduler.ts`
- Purpose: central redraw/animation orchestrator for Mithril DOM and canvas rendering.
- Important symbols/config: `scheduleFullRedraw`, `scheduleCanvasRedraw`, `startAnimation`, `addCanvasRedrawCallback`, patched `m.redraw` and `m.mount`, `perfStats`.
- Dependencies/integration: globally mediates UI redraw order: animation callbacks, optional DOM redraw, then canvas redraw, then post-redraw callbacks.
- Risks/study notes: this module monkey-patches Mithril globals, so it is foundational. `syncCanvasRedraw()` guards reentrancy with `isRedrawing`. Mounted components are redrawn manually via `m.render(..., redrawCb)` to preserve Mithril auto-redraw behavior.

## `sources/perfetto/ui/src/core/router.ts`
- Purpose: parses and normalizes client-side `#!` routes plus route args, and propagates `local_cache_key` across navigations.
- Important symbols/config: `ROUTE_PREFIX`, `Route`, `Router.navigate`, `parseFragment`, `parseUrl`, `crashIfLivelock`.
- Dependencies/integration: uses Mithril query parsing/building and `ROUTE_SCHEMA` validation. `load_trace.ts` navigates through this router after trace load.
- Risks/study notes: `onhashchange` may rewrite history entries to normalize args/fragments or propagate `local_cache_key`; livelock detection trips if >20 rewrites in 1s. Search-string args are merged with fragment args, with fragment taking precedence.

## `sources/perfetto/ui/src/core/router_unittest.ts`
- Purpose: coverage for route parsing and route/search arg precedence.
- Important symbols/config: tests search vs fragment parsing, `+` decoding, nested fragment parsing, page/subpage splitting, boolean coercion, and invalid arg coercion.
- Dependencies/integration: validates behavior expected by router consumers and route schema coercion.
- Risks/study notes: no tests for `local_cache_key` propagation or livelock rewriting.

## `sources/perfetto/ui/src/core/scroll_helper.ts`
- Purpose: helper for scrolling/zooming horizontally in time and vertically to tracks without mutating selection.
- Important symbols/config: `scrollTo`, `focusHorizontalRangePercentage`, `focusHorizontalRange`, `verticalScrollToTrack`.
- Dependencies/integration: delegates horizontal operations to `TimelineImpl` and vertical operations to DOM/workspace/track manager. `SelectionManager.scrollToSelection()` uses this.
- Risks/study notes: instant events are treated specially. Invalid `viewPercentage` only logs and falls back to `0.5`. Vertical scrolling depends on DOM ids matching workspace track node ids.

## `sources/perfetto/ui/src/core/search_data.ts`
- Purpose: shared type definitions for search summaries and result buffers.
- Important symbols/config: `SearchSource`, `SearchSummary`, `CurrentSearchResults`.
- Dependencies/integration: used by `search_manager.ts` and `sql_search.ts`.
- Risks/study notes: typed arrays imply fixed, columnar result storage; track URIs and sources remain JS arrays.

## `sources/perfetto/ui/src/core/search_manager.ts`
- Purpose: search orchestration, async debouncing/serialization, result navigation, and provider registration.
- Important symbols/config: feature flag `datasetSearch`; `search`, `stepForward`, `stepBackwards`, `executeDatasetSearch`; state fields `_searchGeneration`, `_results`, `_resultIndex`, `_searchInProgress`.
- Dependencies/integration: depends on `Engine`, `TrackManagerImpl`, `TimelineImpl`, `Workspace`, `AsyncLimiter`, `executeSqlSearch`, `searchTrackEvents`, and provider extensions.
- Risks/study notes: stale searches are dropped via generation checks. `AsyncLimiter` serializes work but does not cancel underlying queries. Dataset search assumes all provider-backed results are source `'event'` and fills unknown `utid` with `-1`.

## `sources/perfetto/ui/src/core/search_result_utils.ts`
- Purpose: compare two search result sets and format differences for diagnostics.
- Important symbols/config: `compareSearchResults`, `searchResultsAreEqual`, `formatSearchResultDifference`, plus `SearchResultEvent` and `SearchResultDifference`.
- Dependencies/integration: standalone utility, likely for validating dataset search vs SQL search.
- Risks/study notes: comparisons key solely by numeric `id`; duplicate ids in one result set would be collapsed by the map-based comparison.

## `sources/perfetto/ui/src/core/selection_manager.ts`
- Purpose: owns selection state, selection restoration, SQL-event resolution, details panel lifecycle, and selection-driven scrolling/tab/search side effects.
- Important symbols/config: `selectTrackEvent`, `selectArea`, `resolveSqlEvents`, `selectSqlEvent`, `selectSearchResult`, `scrollToSelection`, `getTimeSpanOfSelection`, `registerAreaSelectionTab`.
- Dependencies/integration: heavily tied to `Engine`, `TrackManagerImpl`, `NoteManagerImpl`, `ScrollHelper`, search result types, serialized state, modal UI, and dataset abstractions (`UnionDataset`).
- Risks/study notes: async selection-detail loads are serialized via `detailsPanelLimiter`; selection object is set only after details resolve for track events. SQL-event resolution groups tracks by dataset filter column, then unions datasets; this is powerful but complex and sensitive to dataset/filter correctness. Deserialization failures surface as a user modal instead of hard failure.

## `sources/perfetto/ui/src/core/settings_manager.ts`
- Purpose: typed settings registry backed by generic storage with zod validation, caching, reload detection, and immutable returned values.
- Important symbols/config: `PERFETTO_SETTINGS_STORAGE_KEY`, `SettingImpl`, `SettingsManagerImpl`, `deepFreeze`, `isReloadRequired`, `resetAll`.
- Dependencies/integration: depends on `zod` types and the abstract `Storage` interface; plugins register settings through proxies from app/trace/plugin manager layers.
- Risks/study notes: `load()` validates only already-registered settings, but constructor calls it before any registration, so invalid stored values are effectively normalized lazily in `SettingImpl.get()` rather than eagerly persisted. `getAllSettings()` sorts by `name`, while the test description says “sorted by id”. Equality/default/reload checks use `JSON.stringify`, so property order matters for object values.

## `sources/perfetto/ui/src/core/settings_manager_unittest.ts`
- Purpose: coverage for registration, persistence, reset behavior, reload detection, caching, and runtime immutability.
- Important symbols/config: `MockStorage`, three basic setting descriptors, cache invalidation tests via `safeParse` spying.
- Dependencies/integration: exercises `SettingsManagerImpl` through the abstract storage layer.
- Risks/study notes: tests confirm sort order by current sample data but not the name-vs-id intent mismatch. No coverage for invalid stored values being auto-corrected on save.

## `sources/perfetto/ui/src/core/side_panel_manager.ts`
- Purpose: registry and visibility/current-tab state for a side panel.
- Important symbols/config: `registerTab`, `showTab`, `visible`, `currentTabUri`, `resolveTab`, `registeredTabs`.
- Dependencies/integration: trace/app proxies expose this to plugins for side-panel tabs.
- Risks/study notes: duplicate `uri` registration silently overwrites because raw `Map.set` is used. `showTab()` warns instead of throwing on unknown tabs.

## `sources/perfetto/ui/src/core/sidebar_manager.ts`
- Purpose: registry and visibility state for sidebar menu items.
- Important symbols/config: `SidebarMenuItemInternal`, `addMenuItem`, `visible`, `toggleVisibility`; ids are generated as `sidebar_N`.
- Dependencies/integration: `TraceImpl` wraps app sidebar registration so trace-scoped items are disposed on trace unload.
- Risks/study notes: visibility toggling is disabled entirely when sidebar is configured disabled.

## `sources/perfetto/ui/src/core/sql_search.ts`
- Purpose: SQL-backed search implementation across sched slices, generic slices/args, and Android logs.
- Important symbols/config: `executeSqlSearch`, track lookup maps `trackUrisByCpu` and `trackUrisByTrackId`, use of `escapeSearchQuery` and `sqliteString`.
- Dependencies/integration: depends on engine SQL queries and track metadata (`cpu`, `trackIds`, track kinds). Returns `CurrentSearchResults` consumed by `SearchManagerImpl`.
- Risks/study notes: if no matching `utid`s are found, the generated `where utid in (...)` clause needs engine tolerance for empty lists. Results are preallocated to `res.numRows()` but `totalResults` may be smaller after skipping rows with unresolved tracks; callers must respect `totalResults`.

## `sources/perfetto/ui/src/core/startup_command_allowlist.ts`
- Purpose: explicit allowlist of command ids permitted to auto-run at trace startup.
- Important symbols/config: `STARTUP_COMMAND_ALLOWLIST` array and `STARTUP_COMMAND_ALLOWLIST_SET`.
- Dependencies/integration: `load_trace.ts` executes startup commands; allowlist enforcement likely happens inside command execution paths.
- Risks/study notes: only exact command ids are supported; comments indicate manual expansion over time.

## `sources/perfetto/ui/src/core/state_serialization.ts`
- Purpose: serialize/deserialize trace UI state excluding the outer trace-source permalink wrapper.
- Important symbols/config: `serializeAppState`, `parseAppState`, `deserializeAppStatePhase1`, `deserializeAppStatePhase2`, `JsonSerialize`.
- Dependencies/integration: depends on `TraceImpl`, zod schema/types from `state_serialization_schema.ts`, result helpers, and `HighPrecisionTimeSpan`. `load_trace.ts` runs phase 1 before plugins and phase 2 after plugins.
- Risks/study notes: selection serialization stores only one current selection. Phase split is important: plugin store state is restored before plugin loading; viewport/pins/notes/selection are restored after plugins and tracks exist. `JsonSerialize` is required for bigint-safe JSON encoding.

## `sources/perfetto/ui/src/core/state_serialization_schema.ts`
- Purpose: zod schema and types for serialized app state, including bigint-as-string coercion.
- Important symbols/config: `SERIALIZED_STATE_VERSION = 1`, `zTime`, `SELECTION_SCHEMA`, `NOTE_SCHEMA`, `STORE_SCHEMA`, `APP_STATE_SCHEMA`.
- Dependencies/integration: shared contract for state serialization/parsing.
- Risks/study notes: version bumps are reserved for breaking changes that cannot be handled compatibly. `eventId` remains a string in serialized track-event selections; conversion happens later.

## `sources/perfetto/ui/src/core/statusbar_manager.ts`
- Purpose: simple status bar item registry.
- Important symbols/config: `registerItem`, `statusBarItems`.
- Dependencies/integration: exposed on `TraceImpl` as trace-scoped statusbar state.
- Risks/study notes: no disposal/removal path yet; comments explicitly say it is not meant for multi-plugin concurrent use.

## `sources/perfetto/ui/src/core/storage.ts`
- Purpose: abstraction for object-based persistence backends.
- Important symbols/config: `Storage.load()` and `Storage.save(...)`.
- Dependencies/integration: implemented by `LocalStorage`, consumed by `SettingsManagerImpl` and tests.
- Risks/study notes: interface is intentionally minimal; schema/error handling lives above it.

## `sources/perfetto/ui/src/core/tab_manager.ts`
- Purpose: registry and lifecycle manager for bottom drawer tabs and details panels.
- Important symbols/config: `registerTab`, `addDefaultTab`, `showTab`, `hideTab`, `resolveTabs`, `tabPanelVisibility`, `DrawerPanelVisibility`.
- Dependencies/integration: used by `TraceImpl`; `load_trace.ts` opens default tabs via `decideTabs`. Tabs can be ephemeral and auto-unregister on hide/dispose.
- Risks/study notes: `current_selection` is a special permanent tab. `showTab()` auto-expands the drawer only until the user manually changes visibility once.

## `sources/perfetto/ui/src/core/timeline.ts`
- Purpose: high-frequency shared timeline state: visible window, hover/highlight state, panning, zooming, fitting ranges into view, timestamp formatting, and animated viewport transitions.
- Important symbols/config: `TimelineImpl`, `pan`, `zoom`, `panIntoView`, `panSpanIntoView`, `setVisibleWindow`, `getTimeAxisOrigin`, animation internals (`animateToWindow`, `onAnimation`), constants `MIN_DURATION`, `ANIMATION_DURATION_MS`, `SPAM_DETECTION_THRESHOLD_MS`.
- Dependencies/integration: depends on high-precision time/span types, trace info, settings (`timestampFormat`, `durationPrecision`, `timezoneOverride`), and the global `raf`.
- Risks/study notes: animation spam detection intentionally falls back to instant updates if calls arrive too quickly or while animating. Time-axis origin logic supports raw trace time, UTC, trace timezone, and custom timezone via `timezoneOffsetMap`. Most setters redraw canvases only, not the full DOM.

## `sources/perfetto/ui/src/core/timeline_unittest.ts`
- Purpose: extensive behavioral coverage for viewport math in `TimelineImpl`.
- Important symbols/config: custom matcher `toHaveViewport`, mocked `raf.scheduleCanvasRedraw`, large matrix of tests for pan/zoom/panIntoView/panSpanIntoView and bounds clamping.
- Dependencies/integration: validates the timeline’s numeric/precision behavior without real rendering.
- Risks/study notes: animation paths are mostly bypassed via `animation: 'step'`; time-axis-origin formatting logic is not covered here.

## `sources/perfetto/ui/src/core/trace_impl.ts`
- Purpose: concrete trace-scoped façade exposed to plugins and UI, wiring together managers and trace-local cleanup.
- Important symbols/config: fields for `engine`, `timeline`, `search`, `selection`, `tabs`, `tracks`, `workspaces`, `notes`, `flows`, `statusbar`, `minimap`, `initialPage`, `store`, `trash`; proxy getters for commands/sidebar/pages/settings/omnibox/sidePanel.
- Dependencies/integration: central composition root after a trace is loaded. It binds `SelectionManager` side effects, wraps app-scoped registries so trace-scoped registrations are auto-disposed, and exposes trace opening/navigation helpers back to the app.
- Risks/study notes: `trash` is critical for lifecycle hygiene. `getTraceFile()` only works for downloadable sources and throws otherwise. Search manager is initialized against `this.workspaces.currentWorkspace` at construction time; study how workspace switching interacts with search.

## `sources/perfetto/ui/src/core/trace_info_impl.ts`
- Purpose: extends public `TraceInfo` with the internal `TraceSource`.
- Important symbols/config: `TraceInfoImpl` interface only.
- Dependencies/integration: used by `TraceImpl` and load/caching logic that need both public metadata and source details.
- Risks/study notes: no logic here; this is an internal typing bridge.

## `sources/perfetto/ui/src/core/trace_source.ts`
- Purpose: discriminated union defining all supported trace input sources plus optional serialized app state.
- Important symbols/config: `TraceSource` union with `FILE`, `MULTIPLE_FILES`, `URL`, `STREAM`, `HTTP_RPC`, `ARRAY_BUFFER`; array-buffer-specific `uuid`, `localOnly`, `pluginArgs`.
- Dependencies/integration: consumed heavily by `load_trace.ts`, caching, plugin opener args, and download/share logic.
- Risks/study notes: only `ARRAY_BUFFER` carries plugin opener args and cache UUID hints. `serializedAppState` sits in shared `CommonTraceProps`, enabling state restoration regardless of source type.

## `sources/perfetto/ui/src/core/trace_stream.ts`
- Purpose: chunked streaming abstractions for files, array buffers, HTTP fetches, and multi-file TAR-on-the-fly packaging.
- Important symbols/config: `TRACE_SLICE_SIZE = 32 MiB`; `TraceFileStream`, `TraceBufferStream`, `TraceHttpStream`, `TraceMultipleFilesStream`; TAR state machine types.
- Dependencies/integration: `load_trace.ts` reads these streams and feeds chunks to the engine parser. Multi-file streaming relies on TraceProcessor TAR import support.
- Risks/study notes: `TraceBufferStream` explicitly requires a real `ArrayBuffer`, not a `Uint8Array`, to avoid subtle slice semantics. In `TraceMultipleFilesStream`, the `CONTENT` state adds `bytesRead` using the inner stream’s cumulative byte count, which is worth auditing for double-counting across multiple chunks of one file.

## `sources/perfetto/ui/src/core/track_manager.ts`
- Purpose: track registry, overlay registry, filter state, and crash containment wrapper for track rendering.
- Important symbols/config: `TrackManagerImpl`, `TrackWrapper`, `TrackFilterState`, `trackMatchesFilter`, `scrollToTrackNodeId`.
- Dependencies/integration: foundational for rendering, search, selection, scrolling, and workspace interactions. `TrackWrapperImpl` catches render exceptions and suppresses further renders for that track.
- Risks/study notes: track wrapper containment avoids whole-UI crashes but can permanently hide a broken track until reload. Filtering supports free-text plus named criteria predicates. `scrollToTrackNodeId` is a cross-module handoff used by scroll helper and track panel rendering.

## `sources/perfetto/ui/src/core/track_manager_unittest.ts`
- Purpose: verifies wrapped-track behavior, especially crash containment and wrapper reuse.
- Important symbols/config: mocked renderer/track, dummy render context, assertions around `getWrappedTrack`.
- Dependencies/integration: tests the wrapper layer rather than broader track/filter/overlay logic.
- Risks/study notes: no coverage for overlays, filtering, or `scrollToTrackNodeId`.

## `sources/perfetto/ui/src/core/vite_live_reload.ts`
- Purpose: dev-only Vite full-reload interception that batches changed paths and prompts the user before reloading.
- Important symbols/config: `VITE_RELOAD_CANCEL_MSG`, `DEBOUNCE_DELAY_MS`, `initViteLiveReload()`.
- Dependencies/integration: depends on `import.meta.hot` and a `debounce` helper; throws a sentinel error to cancel Vite’s automatic reload.
- Risks/study notes: path display is intentionally abbreviated to the last two path segments. The control flow relies on Vite/error-dialog conventions: throwing is the cancellation mechanism, and a separate filter is expected to suppress the sentinel error from user-visible error UI.
