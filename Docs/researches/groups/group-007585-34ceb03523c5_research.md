## `sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/index.ts`
- Purpose: plugin entrypoint for an “Android Input Lifecycle” tab plus related-event arrows linking stages from input read through frame production.
- Key symbols: `AndroidInputLifecyclePlugin`, `visibleRowIds`, `lastAppliedEventId`, `useRowState()`, `applyInitialSelection()`, `getConnections()`, `toggleVisibility()`, `toggleAllVisibility()`.
- Dependencies: loads `android.input` trace-processor module; consumes `AndroidInputEventSource`; registers `RelatedEventsOverlay`, an ephemeral tab backed by `AndroidInputLifecycleTab`, and a command `Android: View Input Lifecycle`.
- Integration role: selection-driven UI. It only reacts to `track_event` selections on tracks tagged with `SLICE_TRACK_KIND`, then asks the source for `InputChainRow[]` and emits `ArrowConnection[]` between adjacent navigation targets.
- Risks/study notes: overlay recomputation depends on current selection and `QuerySlot` caching inside the source; non-slice selections silently yield empty state; `applyInitialSelection` only auto-expands the first row containing the selected event id and resets on tab hide.

## `sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/tab.ts`
- Purpose: Mithril tab component rendering lifecycle rows as a grid with visibility toggles, pinning toggles, latency cells, and navigation anchors.
- Key symbols: `AndroidInputLifecycleTabAttrs`, `AndroidInputLifecycleTab`, `isRowPinned()`, `togglePinning()`, `renderCell()`.
- Dependencies: Perfetto grid widgets, `DurationWidget`, `Checkbox`, `EmptyState`, `DetailsShell`, `Spinner`, `TrackPinningManager`, and `Trace.selection.selectTrackEvent`.
- Integration role: purely presentational layer for `InputChainRow`; translates row fields like `durReader`, `deltaDispatch`, `navFrame` into UI and user actions.
- Risks/study notes: “Pin” means every `allTrackUris` entry must already be pinned; missing durations show `-`; navigation does not switch the current tab, so users stay in the lifecycle panel while selection changes.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/android_lock_contention_event_source.ts`
- Purpose: query/caching layer for lock-contention details, merged owner views, monitor-thread-state summaries, and blocked-function summaries.
- Key symbols: `LockContentionDetails`, `ContentionState`, `ContentionBlockedFunction`, `AndroidLockContentionEventSource`, `use()`, `useMerged()`, `useAllDetails()`, `fetchDetails()`, `resolveEventId()`, `fetchMonitorDetails()`, `fetchFallbackDetails()`.
- Dependencies: `QuerySlot` and `SerialTaskQueue` for serialized cached queries; heavy use of trace SQL tables/views such as `android_monitor_contention_chain`, `android_all_lock_contentions`, `__android_lock_contention_owner_events`, `android_all_lock_contention_thread_state_by_txn`.
- Integration role: normalizes multiple contention sources into one UI-friendly shape, including owner-track URIs and optional Binder/navigation metadata.
- Risks/study notes: SQL is string-interpolated with ids/URIs-derived numbers; `fetchAllDetails()` is N+1 for monitor rows; some fields are defaulted aggressively (`''`, `'Unknown Thread'`, `undefined`), so callers should not treat emptiness as authoritative absence.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/index.ts`
- Purpose: main plugin for custom owner tracks, arrow overlays, navigation history, and debugging commands around Android lock contention.
- Key symbols: `AndroidLockContentionPlugin`, `connectionsSlot`, `highlightedTargetIds`, `pinningManager`, `currentBlockedSlice`, `contextualJump()`, `selectAndNavigate()`, `fetchConnections()`, `registerOwnerTrack()`, `LockContentionNavigation`.
- Dependencies: `LOCK_CONTENTION_SQL` bootstraps backing tables; uses `SliceTrack`, `SourceDataset`, `TrackNode`, `RelatedEventsOverlay`, `TrackPinningManager`, `enrichDepths()`, `addDebugSliceTrack()`.
- Integration role: materializes synthetic “blocking contentions by owner thread” tracks, wires `]`/`[` navigation, and bridges between original slices and custom owner views with arrows.
- Risks/study notes: `contextualJump()` appears to query the same owner-events table twice, so the second branch may be redundant or mistaken; connection-building does per-target extra queries (`slice` lookup, depth enrichment); `registerOwnerTrack()` creates workspace nodes but only inserts beside a thread node when a matching base track is found.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/lock_contention_sql.ts`
- Purpose: trace SQL bundle that defines the normalized contention model used by the lock-contention UI plugin.
- Key symbols/config: `LOCK_CONTENTION_SQL`; creates `android_lock_contention`, `android_all_lock_contentions`, `__android_lock_contention_owner_events`, `_all_lock_blocking_utids`, `android_all_lock_contention_thread_state`, and aggregation views for thread states and blocked functions.
- Dependencies: includes `intervals.intersect`, `android.monitor_contention`, `slices.with_context`; relies on `thread_slice`, `thread`, `thread_state`, and monitor-contention tables.
- Integration role: converts ART lock-contention slices plus monitor contention rows into a single owner-centric dataset with synthetic names and layout depths.
- Risks/study notes: parsing depends on slice-name patterns like `Lock contention*(owner tid: *)*`; owner thread inference is heuristic; interval joins exclude negative durations; synthetic labels differ for monitor vs non-monitor events, which matters for UI consistency.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/lock_owner_details_panel.ts`
- Purpose: rich details panel for owner-track slices, showing affected blocked threads, monitor contention cards, pinning controls, and navigation actions.
- Key symbols: `LockOwnerDetailsPanel`, `ArtContentionsGrid`, `MonitorContentionCard`, `renderLockName()`, `renderStatesTable()`, `renderFunctionsTable()`.
- Dependencies: `AndroidLockContentionEventSource`, plugin state (`highlightedTargetIds`, `pinningManager`, `currentBlockedSlice`), various grid/card/callout widgets, and `translateState()` for thread-state labels.
- Integration role: turns merged owner-scope data into an explorable root-cause UI, including Binder hints and nested-contention callouts.
- Risks/study notes: `load()` fetches merged details and then individually fetches monitor summaries, so large owner groups may be slow; selection toggles mutate plugin sets directly; “Go to culprit” icon on culprit column pins the blocking track instead of selecting it, which is a behavior worth noticing.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/styles.scss`
- Purpose: styling for the lock-owner details panel, including toolbar, selected rows, cards, callouts, and monospace metadata.
- Key symbols/config: BEM-style namespace `.pf-lock-owner-panel__*`; uses Perfetto CSS variables with fallback literals.
- Dependencies: consumed by the plugin entrypoint via `import './styles.scss';`.
- Integration role: gives visual structure to the custom details panel, especially selection highlighting and card layout.
- Risks/study notes: mostly presentation-only; several utility classes (`__bold`, `__muted`, `__action-text`) are defined but not obviously referenced in the visible TS.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/index.ts`
- Purpose: top-level Android logcat plugin registering tracks, a persistent logs tab, area-selection aggregation, and search support.
- Key symbols: `DEFAULT_STATE`, `AndroidLogPluginState`, `getMachineIds()`, `THREADS_QUERY`, `ProcessGroup`, plugin `onTraceLoad()`.
- Dependencies: `createAggregationTab`, `LogPanel`, `AndroidLogSelectionAggregator`, `createAndroidLogTrack` / per-process / per-thread renderers, `TrackNode`, `escapeSearchQuery`, `ANDROID_LOGS_TRACK_KIND`.
- Integration role: discovers `android_logs`, builds a hierarchy `Android logs -> process -> thread`, persists filter state in mounted store, and exposes “Show android logs tab”.
- Risks/study notes: machine IDs are inferred from `machine`, not necessarily only machines with logs; process/thread grouping is based on current `android_logs` contents; track descriptions include an external docs link.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/log_selection_aggregator.ts`
- Purpose: area-selection aggregator for Android logs, producing a temporary SQL table and pivotable aggregation tab content.
- Key symbols: `AndroidLogSelectionAggregator`, `probe()`, `prepareData()`, `getColumnDefinitions()`.
- Dependencies: aggregation adapter interfaces, `ANDROID_LOGS_TRACK_KIND`, `Trace.selection.selectSqlEvent`, `Anchor`, `Icons.UpdateSelection`.
- Integration role: when the selected area covers log tracks, it snapshots matching logs into a temp table named by aggregator id and exposes grouping by `tag` and `prio`.
- Risks/study notes: time filtering is inclusive on both ends; if selected tracks are summary tracks without `utid` tags, the query widens to all logs in the time window; table name is fixed (`android_log_aggregation`), so concurrent reuse assumes lifecycle isolation by the aggregation system.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_panel.scss`
- Purpose: log-panel row color scheme and highlight styling.
- Key symbols/config: `log-level-color()` Sass helper; `.pf-logs-panel__row--{debug,verbose,info,warn,error,fatal,highlighted}`.
- Dependencies: imported through plugin styles.
- Integration role: maps log priorities to visual emphasis in the grid.
- Risks/study notes: uses `color-mix`, so rendering depends on browser support; highlighting is a background only, layered on top of priority text color.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_panel.ts`
- Purpose: main Android Logs tab UI, including filter controls, paged virtualized grid, hover timestamp syncing, and SQL-backed filtering.
- Key symbols: `LogFilteringCriteria`, `LogPanel`, `LogsFilters`, `updateLogView()`, `updateLogEntries()`, `composeGlobMatch()`, `serializeTags()`, `LOG_PRIORITIES`.
- Dependencies: Mithril widgets, `QuerySlot`/`SerialTaskQueue`, `Trace.timeline`, `Store<LogFilteringCriteria>`, trace SQL helpers `escapeQuery`, `escapeSearchQuery`, `escapeRegexQuery`.
- Integration role: builds a temp `filtered_logs` table from filter state, then pages visible-window rows out of it for fast scrolling and synchronized timeline hover.
- Risks/study notes: `updateLogView()` recreates `filtered_logs` each filter change and relies on `AsyncDisposable` cleanup; text search uses `glob`, not full regex, and tag “regex” mode actually emits `tag glob ...` using `escapeRegexQuery`; no debounce on text input means frequent requerying.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_track.ts`
- Purpose: track-renderer factory for summary, per-process, and per-thread Android log tracks plus their lightweight details panels.
- Key symbols: `PRIO_TO_COLOR`, `LOGS_SQL`, `LOGS_SCHEMA`, `makeDetailsPanel()`, `createAndroidLogTrack()`, `createPerProcessLogTrack()`, `createPerThreadLogTrack()`.
- Dependencies: `SliceTrack`, `SourceDataset`, color helpers, `DetailsShell`, `Timestamp`, `Spinner`.
- Integration role: projects `android_logs` into instant-event slice tracks, assigning synthetic depth from priority and loading message/thread metadata lazily in details panels.
- Risks/study notes: details-panel async queries mutate local variables and depend on redraws elsewhere; `rootTableName: 'android_logs'` is only set for per-thread tracks; all events are rendered as fixed-width boxes rather than duration slices.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/styles.scss`
- Purpose: style entrypoint for the Android Log plugin.
- Key symbols/config: single `@import "logs_panel";`.
- Dependencies: Sass import chain.
- Integration role: ensures `logs_panel.scss` is bundled when plugin `index.ts` imports `./styles.scss`.
- Risks/study notes: no additional styling logic here.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLongBatterySupport/index.ts`
- Purpose: utility/support plugin for long-battery-oriented plugins, providing grouping, materialized slice/counter track helpers, and feature detection.
- Key symbols: `groups`, `getOrCreateGroup()`, `addSliceTrack()`, `addCounterTrack()`, `features()`, `findFeatures()`.
- Dependencies: `StandardGroupsPlugin` dependency, `SliceTrack.createMaterialized`, `CounterTrack.createMaterialized`, `TrackNode`, `Engine`, `SourceDataset`.
- Integration role: shared infrastructure layer for plugins like long battery tracing, Bluetooth, contained traces, and Day Explorer.
- Risks/study notes: feature detection is cached per plugin instance; feature heuristics are table/name based and may miss variant schemas; `findFeatures()` swallows google3 module include failures intentionally.

## `sources/perfetto/ui/src/plugins/com.android.AndroidLongBatteryTracing/index.ts`
- Purpose: large feature plugin that builds battery/network/wakeup/cpu/device-state tracks from many Android stdlib and google3 modules.
- Key symbols/config: SQL constants such as `PACKAGE_LOOKUP`, `NETWORK_SUMMARY`, `RADIO_TRANSPORT_TYPE`, `KERNEL_WAKELOCKS_STATSD`, `HIGH_CPU`; helper methods `addBatteryStatsState`, `addDeviceState`, `addNetworkSummary`, `addAtomCounters`, `addAtomSlices`, `addWakeups`, `addHighCpu`.
- Dependencies: `AndroidLongBatterySupport`, `StandardGroupsPlugin`, many trace-processor modules (`android.battery_stats`, `android.suspend`, `android.network_packets`, google3 telemetry extractors, etc.), `SourceDataset`.
- Integration role: orchestrates a large battery-analysis workspace by conditionally materializing tracks based on discovered features.
- Risks/study notes: many SQL strings interpolate names directly from query results; several helper calls in `addNetworkSummary()` are not awaited, so track creation may race or continue in background; this file is a key map of domain-specific data transformations rather than UI logic.

## `sources/perfetto/ui/src/plugins/com.android.AndroidNetwork/index.ts`
- Purpose: command-only plugin for creating ad hoc debug tracks for battery event slices and computed network activity.
- Key symbols: `addSimpleTrack()`, commands `com.android.AddBatteryEventsTrack` and `com.android.AddNetworkActivityTrack`.
- Dependencies: `addDebugSliceTrack`, `Trace.omnibox`, trace metrics via `RUN_METRIC('android/network_activity_template.sql', ...)`.
- Integration role: user-driven exploratory tooling rather than automatic track registration.
- Risks/study notes: user input is interpolated directly into SQL/metric args; `SELECT IMPORT('android.battery_stats')` differs from the more common `INCLUDE PERFETTO MODULE`; network activity view names are timestamp-suffixed to avoid collisions.

## `sources/perfetto/ui/src/plugins/com.android.AndroidPerf/index.ts`
- Purpose: command collection for Android performance debugging, mostly query-page shortcuts and debug track generation.
- Key symbols: commands for Binder graphs, monitor-contention graphs, sched latency, app process/intent starts, and `CounterByFtraceEventArgs`; helper `addAppProcessStartsDebugTrack()`.
- Dependencies: `QueryPagePlugin`, debug track helpers, `getTimeSpanOfSelectionOrVisibleWindow`, `Trace.omnibox`.
- Integration role: exposes reusable canned investigations over existing stdlib modules and raw ftrace/trace tables.
- Risks/study notes: heavy user-input interpolation into SQL; query results tabs are opened immediately without guarding for missing modules/tables beyond included modules; “Counter by ftrace event args” dynamically discovers keys from data.

## `sources/perfetto/ui/src/plugins/com.android.AndroidPerfTraceCounters/index.ts`
- Purpose: optional plugin for perf-trace-counter traces, exposing a command to build runtime IPC debug tracks and summary stats for a thread.
- Key symbols: `PERF_TRACE_COUNTERS_PRECONDITION`, command `com.android.AddThreadRuntimeIPCTrack`.
- Dependencies: `QueryPagePlugin`, `addDebugSliceTrack`, `ftrace_event` args like `inst`, `cyc`, `stallbm`, `l3dm`.
- Integration role: only activates when trace metadata indicates `sched_switch_with_ctrs` was collected; then correlates ftrace counters with sched slices for a chosen TID.
- Risks/study notes: precondition checks `trace_config_pbtxt` text rather than validating tables directly; nested correlated subqueries may be expensive on large traces; track title has a typo (`Rutime IPC`).

## `sources/perfetto/ui/src/plugins/com.android.AndroidStartup/details_panel.ts`
- Purpose: custom details panel for Android startup slices with package/type metadata and a “Go to process” action.
- Key symbols: `StartupDetailsPanel`, `StartupInfo`, `load()`, `goToProcess()`.
- Dependencies: `ProcessThreadGroupsPlugin`, `findMainThreadTrackUri()`, `scrollToTrackAndSelect()`, `DetailsShell`, `Tree`, `Timestamp`, `DurationWidget`.
- Integration role: enriches startup track selections with main-thread lookup so users can jump from startup summary to process/thread tracks.
- Risks/study notes: relies on selection rows being enriched with `name`, `startup_type`, and `upid` fields from the dataset; main-thread track ID is looked up on load with a separate query.

## `sources/perfetto/ui/src/plugins/com.android.AndroidStartup/index.ts`
- Purpose: startup plugin entrypoint that registers startup summary/breakdown tracks, optional optimization child track, and route-driven auto-navigation to a process main thread.
- Key symbols: `STARTUP_TRACK_URI`, `BREAKDOWN_TRACK_URI`, `StartupArgs`, `getStartupArgsFromRouteArgs()`, static `onActivate()`, `selectStartupMainThread()`.
- Dependencies: `SliceTrack.createMaterialized`, stdlib modules `android.startup.startups` and `android.startup.startup_breakdowns`, `ProcessThreadGroupsPlugin`, `StartupDetailsPanel`, `optimizationsTrack()`.
- Integration role: makes startup analysis first-class in the workspace and supports deep-link-like route args for auto-selection.
- Risks/study notes: `startupArgs` is module-global mutable state set at activation time; route args permit package/startup targeting but all filtering is plain SQL string interpolation; selection of the main thread waits on `ctx.onTraceReady`.

## `sources/perfetto/ui/src/plugins/com.android.AndroidStartup/navigate.ts`
- Purpose: shared navigation helpers for startup-related jumps.
- Key symbols: `findMainThreadTrackUri()`, `scrollToTrackAndSelect()`.
- Dependencies: `Trace.currentWorkspace.flatTracks`, `trace.tracks.getTrack()`, `trace.scrollTo()`, `trace.selection.selectArea()`.
- Integration role: centralizes “find track by tagged track id” and “scroll plus area-select time range” behavior for both the startup details panel and auto-selection flow.
- Risks/study notes: `findMainThreadTrackUri()` only searches the current workspace tree, so hidden/unmounted tracks outside that tree are not found; `scrollToTrackAndSelect()` selects an area even when `tracksToSelect` is empty.

## `sources/perfetto/ui/src/plugins/com.android.AndroidStartup/optimizations.ts`
- Purpose: builds optional startup optimization/status tracks, including per-startup class-loading child tracks and a synthesized compilation-state summary.
- Key symbols: `optimizationsTrack()`, `_startup_compilation_state` SQL functions, `_startup_optimization_slices`, `classLoadingTrack()`.
- Dependencies: `android.startup.startups` module, `SliceTrack`, `SourceDataset`, `DebugSliceTrackDetailsPanel`.
- Integration role: augments startup analysis with compilation/class-loading evidence tied to startup ids and packages.
- Risks/study notes: class-loading child tracks filter on column `id` even though query selects `slice_id as id` and does not visibly select `startup_id`, so correctness depends on `android_class_loading_for_startup` exposing rows whose `slice_id` equals startup id or on some hidden assumption; this is a good file to verify against actual schema.

## `sources/perfetto/ui/src/plugins/com.android.AvfVmCpuTimeline/index.ts`
- Purpose: identifies likely AVF VM vCPU/vhost threads and lets users add per-UTID sched timeline tracks.
- Key symbols: `validTargets`, `findValidTargets()`, `createTargetVmTrack()`, `selectValidTarget()`, `prepareSelectMessage()`.
- Dependencies: `SliceTrack`, `SourceDataset`, `TrackNode`, `Trace.omnibox`, raw `sched` and `thread` tables.
- Integration role: command-driven diagnostic helper for virtualization traces; auto-adds one default target track and optionally more via `Shift+V`.
- Risks/study notes: detection is name-based (`%vhost%` / `%vcpu%`) and may over/under-match; uses `alert()` for UX/error reporting; details panel is intentionally blank because data is not from `slice`.

## `sources/perfetto/ui/src/plugins/com.android.Bluetooth/index.ts`
- Purpose: long-battery-style Bluetooth analysis plugin that adds many statsd-derived slice and counter tracks.
- Key symbols/config: dataset builders/constants like `bleScanDataset`, `BLE_RESULTS_DATASET`, `BT_ACTIVITY`, `BT_QUALITY_REPORTS_DATASET`, `BT_BYTES_DATASET`.
- Dependencies: `AndroidLongBatterySupport`, `StandardGroupsPlugin`, `SourceDataset`, `add_package_name!` macro from support plugin’s package lookup setup.
- Integration role: materializes a “Bluetooth” group only when feature detection sees relevant Bluetooth/BLE atoms.
- Risks/study notes: most datasets are derived from `Statsd Atoms` slices and `EXTRACT_ARG`; correctness depends on atom naming stability; `BT_ACTIVITY` uses bit-twiddling over packed state fields, so any encoding change breaks semantics.

## `sources/perfetto/ui/src/plugins/com.android.ContainedTraces/index.ts`
- Purpose: renders externally supplied “contained traces” metadata as slice tracks under an “Other traces” group.
- Key symbols: `ContainedTrace` interface, `onTraceLoad(ctx, args)`.
- Dependencies: `AndroidLongBatterySupport`, `SourceDataset`, plugin args rather than trace contents.
- Integration role: converts plugin activation arguments into synthetic timeline slices with a `link` column to a trace UUID URL.
- Risks/study notes: track SQL is built by concatenating many `UNION ALL` literals; no escaping of subscription/trigger strings is visible; timestamps and durations are expected in milliseconds and converted to ns.

## `sources/perfetto/ui/src/plugins/com.android.CpuPerUid/index.ts`
- Purpose: registers CPU-per-UID counter groups, including summary cluster totals and per-package/per-cluster tracks.
- Key symbols: `_topLevelGroup`, `addCpuPerUidTrack()`, `addSummaryCpuCounters()`, `addCpuCounters()`, `clusterName()`.
- Dependencies: `android.cpu.cpu_per_uid` module, `CounterTrack`, `TrackNode`, `StandardGroupsPlugin`.
- Integration role: builds a top-level “CPU per UID” workspace subtree from tables created by the stdlib module.
- Risks/study notes: `yOverrideMaximum: 100` with `unit: 'ms'` and `yMode: 'rate'` is slightly non-obvious and worth checking against counter semantics; summary and per-UID groups are only created when backing queries return rows.

## `sources/perfetto/ui/src/plugins/com.android.CreateTrackHierarchyFromNames/index.ts`
- Purpose: duplicates tracks whose names contain ` -> ` into a synthetic hierarchical tree based on the name path.
- Key symbols: `NESTING_SEPARATOR`, `createTrackHierarchyFromNames()`, `organizeTrack()`, `_nodeCache`, `lookupTrackGroupOrCreate()`.
- Dependencies: `TrackNode`, `StandardGroupsPlugin`, `TraceProcessorTrackPlugin`.
- Integration role: post-processes the existing workspace tree to make flat name conventions navigable without altering original track registrations.
- Risks/study notes: it clones nodes instead of moving them, so tracks appear twice; cloned nodes reuse the same `uri`; cache is per start node plus joined path string, which is sufficient for this naming scheme but does not dedupe across parents.

## `sources/perfetto/ui/src/plugins/com.android.CujFrameDebugTrack/index.ts`
- Purpose: debug helper that pins jank CUJs and adds a synthetic debug slice track showing frame boundaries relevant to blocking-call analysis.
- Key symbols: command `com.android.CujFrameDebugTrack`, `frameBoundariesConfig()`.
- Dependencies: `AndroidCujsPlugin`, stdlib module `android.frame_blocking_calls.blocking_calls_aggregation`, `addDebugSliceTrack`.
- Integration role: bridges CUJ pinning with the `_extended_frame_boundary` table exported by the blocking-calls aggregation module.
- Risks/study notes: assumes `_extended_frame_boundary` exists after module include; command callback does not await `addDebugSliceTrack`; resulting track is purely debug-oriented and not auto-created.

## `sources/perfetto/ui/src/plugins/com.android.DayExplorer/index.ts`
- Purpose: Day Explorer plugin for energy blame visualization, dynamic counter hierarchies, device-usage slices, and area-selection flamegraphs.
- Key symbols: `DAY_EXPLORER_TRACK_KIND`, plugin store schema, `addDayExplorerCounters()`, `addDayExplorerRecursive()`, `createDayExplorerFlameGraphPanel()`, `computeDayExplorerFlameGraph()`, `addDayExplorerUsage()`.
- Dependencies: `AndroidLongBatterySupport`, `StandardGroupsPlugin`, google3 day-explorer module, `CounterTrack.createMaterialized`, flamegraph utilities, persisted store state.
- Integration role: command-driven construction of a hierarchical energy workspace plus a custom selection tab that aggregates energy over the selected time span.
- Risks/study notes: only available when `google3` feature is present; recursive hierarchy queries may create many tracks; flamegraph ignores selected tracks and uses all Day Explorer tracks if at least one is in the selection.

## `sources/perfetto/ui/src/plugins/com.android.GpuWorkPeriod/index.ts`
- Purpose: discovers Android GPU work-period tracks and groups them by GPU with per-package child slice tracks.
- Key symbols: plugin `onTraceLoad()` loop over `android_gpu_work_period_track`.
- Dependencies: stdlib module `android.gpu.work_period`, `SliceTrack.createMaterialized`, `SourceDataset`, `TrackNode`, `SLICE_TRACK_KIND`.
- Integration role: converts module-provided work-period track metadata into visible UI tracks under `GPU Work Period (GPU N)` groups.
- Risks/study notes: package naming collapses multi-package UIDs to `UID <uid>`; each child track queries `slice` directly by discovered `trackId`; no custom details panel or coloring is added.

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/components.ts`
- Purpose: shared UI/helpers for Heap Dump Explorer views: object links, collapsible sections, size/count renderers, path rendering, bitmap preview, and SQL-backed row counting.
- Key symbols: `InstanceLink`, `Section`, `sizeRenderer`, `countRenderer`, `shortClassName`, `COL_INFO`, `colHeader`, `SQL_PREAMBLE`, `RowCounter`, `PrimOrRefCell`, `BitmapImage`, `renderPath`.
- Dependencies: Mithril, DataGrid filter SQL helpers, heap-explorer local types (`InstanceRow`, `PathEntry`, `PrimOrRef`, `NavState`), tooltip/icon widgets.
- Integration role: foundational UI toolkit for heap explorer screens, especially navigable object references and explanatory column metadata.
- Risks/study notes: `Section()` stores open state in a closure-local variable, so component identity matters; `RowCounter` issues count queries on every filter change; `BitmapImage` creates/revokes blob URLs manually and uses canvas for RGBA raw buffers.

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/download.ts`
- Purpose: tiny browser helper to download a `Uint8Array` as a blob.
- Key symbols: `downloadBlob(name, data)`.
- Dependencies: DOM `Blob`, `URL.createObjectURL`, synthetic anchor click.
- Integration role: utility for exporting heap-explorer-generated binary artifacts.
- Risks/study notes: revokes the object URL immediately after click, which is usually fine in browsers but is the main lifecycle assumption here.

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/format.ts`
- Purpose: formatting helpers for heap explorer sizes, hex ids, and positive/negative delta highlighting.
- Key symbols: `fmtSize`, `fmtHex`, `deltaBgClass`, `fmtDelta`, `fmtSizeDelta`, `deltaBgClassBytes`.
- Dependencies: none beyond JS/TS standard formatting.
- Integration role: centralizes size and delta presentation so multiple heap-explorer views can share thresholds and sign conventions.
- Risks/study notes: uses binary units (`KiB`, `MiB`, `GiB`); delta styling thresholds are in KB-equivalent ranges and intentionally asymmetric only by sign.
