## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/summary.ts`
- Purpose: implements the GPU Compute “Summary” table, including SQL-backed kernel launch aggregation (`fetchKernelSummaryRows`) and a Mithril component (`KernelSummarySection`) for sortable, paginated display.
- Important symbols: `SummaryRow` is the row contract; `SummaryState` caches fetched rows, maxima for proportional bars, sort state, and launch-order mapping; `renderRelPercentBar` normalizes raw values against per-column maxima.
- Dependencies/integration: queries Perfetto trace data through `Engine`, uses `GpuComputeContext.sectionRegistry` to resolve well-known metric IDs, `COMPUTE_RENDER_STAGE_CATEGORY` to restrict `gpu_slice`, and UI helpers from `details.ts`, `humanize.ts`, and shared widgets/icons.
- SQL shape: builds a CTE over `gpu_slice` and `counter`, then extracts slice args like `kernel_demangled_name`, `registers_per_thread`, and `launch.grid_size.*`; duration falls back to `cs.dur` when no metric counter exists.
- Risks: SQL is assembled via string interpolation of metric names without escaping, so correctness depends on trusted registry contents; `rows.sort((a, b) => a.id - b.id)` contradicts the comment about launch-order sorting and could diverge if slice IDs are not chronological; `Number(...)` coercion treats non-numeric strings as `NaN`, which then affects sorting/render fallback.
- Study notes: pagination is client-side over the full fetched set; missing/non-finite metrics are intentionally pushed to sort edges and rendered as em dash or zero-width bar labels.

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/cuda.ts`
- Purpose: defines CUDA-specific terminology labels by calling `createTerminology('CUDA', ...)`.
- Important symbols: exported `cudaTerminology` object provides display variants for `gpu`, `thread`, `warp`, `block`, `grid`, `sm`, `streamingMultiprocessor`, `sharedMem`, and `tensor`.
- Dependencies/integration: depends only on `createTerminology` from local terminology infrastructure; intended to populate `TerminologyRegistry`.
- Risks: purely static data, but correctness of UI wording depends on downstream registration and selection.
- Study notes: CUDA vocabulary maps to canonical NVIDIA terms like `warp`, `block`, `grid`, and `SM`.

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/index.ts`
- Purpose: provides the terminology type system and runtime registry for GPU architecture-specific wording.
- Important symbols: `Term` and `Terminology` interfaces define required label variants; `TerminologyRegistry` stores implementations by ID and exposes `register`, `getIds`, `getAll`, `getOptions`, and fallback `get`; `createTerminology` is a typed constructor helper.
- Dependencies/integration: no external runtime dependencies; consumed by the GPU Compute plugin toolbar and summary/detail views to swap wording dynamically.
- Risks: `TerminologyRegistry.get` silently falls back to the first registered terminology if the requested ID is missing, which can mask configuration errors; throws only when registry is empty.
- Study notes: terminology completeness is enforced structurally at compile time because `createTerminology` requires every field.

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/terminology/opencl.ts`
- Purpose: defines OpenCL-oriented terminology labels for the GPU Compute UI.
- Important symbols: exported `openclTerminology` remaps concepts like `thread -> work-item`, `block -> work-group`, `grid -> NDRange`, `sm -> CU`, and `sharedMem -> local memory`.
- Dependencies/integration: same pattern as CUDA file, using `createTerminology`; expected to be selectable through the toolbar terminology dropdown.
- Risks: static label table only; any mismatch is semantic rather than behavioral.
- Study notes: shows the plugin is architecture-neutral at the UI layer and relies on terminology substitution instead of branching component logic.

## `sources/perfetto/ui/src/plugins/com.meta.GpuCompute/toolbar.ts`
- Purpose: renders the GPU Compute toolbar: kernel selector, current/baseline metric card rows, tab strip, baseline toggle, and “View” popup.
- Important symbols: `KernelSelect` uses `onbeforeupdate` to avoid re-diffing large `<option>` lists; `trunc` limits long labels; local `TabStrip` renders summary/details/analysis tabs; exported `renderToolbar` is the main composition function; `InfoTab` is the allowed tab union.
- Dependencies/integration: relies on `GpuComputeContext` mutable state (`activeInfoTab`, `humanizeMetrics`, `terminologyId`, `analysisProviderHolder`), detail-layer types (`KernelLaunchOption`, `ToolbarInfo`), and shared widgets (`Popup`, `Button`, `Card`, `Switch`, `Select`).
- Behavior: baseline mode is driven externally via callbacks and only changes local tab state automatically when enabling baseline; terminology dropdown options come from `ctx.terminologyRegistry.getOptions()`.
- Risks: `onTabChange` casts arbitrary string keys to `InfoTab`; baseline label resolution is O(n) over the options array each render; state is mutated directly on `ctx`, so correctness depends on redraw discipline outside this file.
- Study notes: this file is the main stateful control surface for the GPU Compute tab even though most data comes from `details.ts`/summary components.

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/aggregate_profiles_page.ts`
- Purpose: page component for browsing aggregate profiles as flamegraphs, with profile selection and dismissible explanations.
- Important symbols: `AggregateProfilesPage` keeps local `profiles`, `monitor`, `flamegraphMetrics`, and `currentTab`; `createFlamegraph` chooses flamegraph state for the selected profile; explanation visibility is persisted in `localStorage` under two keys.
- Dependencies/integration: consumes `Trace`, `AggregateProfile`, page state from `types.ts`, and shared widgets like `FlamegraphPanel`, `TabStrip`, `Callout`, `EmptyState`, `Stack`, `Select`, `Button`.
- Behavior: when `profiles` prop changes, the component resets `selectedProfileId`/`flamegraphState` via `onStateChange`; only the flamegraph tab is implemented, though the tab strip suggests planned future views.
- Risks: CSS class names used here are `pf-aggregate-profiles-page__*`, but the stylesheet in this group uses `.pf-pprof-page__*`, so styling likely does not apply; `currentTab` is local and not persisted; direct `localStorage` use assumes browser environment.
- Study notes: the page is mostly a UI wrapper around precomputed profile metrics supplied by the plugin entrypoint.

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/index.ts`
- Purpose: plugin entrypoint that discovers aggregate profiles from trace tables, mounts page state, registers the `/aggregateprofiles` page, and optionally auto-navigates there.
- Important symbols: plugin ID `dev.perfetto.AggregateProfiles`; `store` holds `AggregateProfilesPageState`; `migratePageState` validates persisted state via zod; `getProfiles` enumerates scopes from `__intrinsic_aggregate_profile`; `getProfileMetrics` builds `QueryFlamegraphMetric` descriptors.
- Dependencies/integration: uses Perfetto plugin/page APIs, zod schema from `types.ts`, engine query helpers `NUM`/`STR`, and `Flamegraph` metric conventions. Depends on trace tables `__intrinsic_aggregate_profile` and `__intrinsic_aggregate_sample`, plus SQL module `callstacks.stack_profile`.
- Behavior: only registers the page/sidebar item if at least one profile has metrics; on `trace.onTraceReady`, navigates to the page if the trace has no tracks.
- Risks: SQL interpolates `scope` directly into the query string without escaping; navigation heuristic is intentionally acknowledged as suboptimal in the TODO; profile discovery serially awaits `getProfileMetrics` per scope.
- Study notes: the per-profile flamegraph metric query aggregates sample values by `callsite_id`, then expands them through `_callstacks_for_stack_profile_samples!`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/styles.scss`
- Purpose: stylesheet intended for the Aggregate Profiles page.
- Important symbols/configuration: defines styles under `.pf-pprof-page` with sub-elements for explanations, tabs, help icon, controls, profile label/select, progress, and loading state.
- Dependencies/integration: imports shared theme variables from `../../assets/theme`.
- Risks: selector root `.pf-pprof-page` does not match the component’s emitted class `.pf-aggregate-profiles-page`, so these rules appear orphaned unless another page uses them.
- Study notes: this mismatch is the clearest maintenance issue in the Aggregate Profiles subset.

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/types.ts`
- Purpose: shared types/schema for Aggregate Profiles page state and discovered profiles.
- Important symbols: `AGGREGATE_PROFILES_PAGE_STATE_SCHEMA` validates optional `flamegraphState` and `selectedProfileId`; `AggregateProfilesPageState` is inferred from zod; `AggregateProfile` holds `id`, `displayName`, and `metrics`.
- Dependencies/integration: imports `FLAMEGRAPH_STATE_SCHEMA` from the flamegraph widget and `QueryFlamegraphMetric` typing from query flamegraph support.
- Risks: state schema is permissive and empty-object fallback is common, so callers must handle absent selection/state.
- Study notes: thin but important contract layer for persisted plugin state.

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/benchmark.ts`
- Purpose: benchmarks alternative SQL aggregation/query-lineage strategies over selected slice-like tracks.
- Important symbols: `ApproachType` enumerates `uri_string`, `track_index`, `groupid`, `no_lineage`; `BenchmarkResult` captures build/execute timing and row count; `SLICELIKE_SPEC` is the dataset schema gate; `buildUnionQuery` chunks large unions into CTEs; `runBenchmarks` repeats approaches three times in randomized order and averages results.
- Dependencies/integration: depends on `Track.renderer.getDataset()`, `SourceDataset`, `UnionDataset`, engine queries, and `performance.now()`. Intended for the UI tab in `benchmark_tab.ts`.
- Behavior: `groupTracksBySource` groups compatible tracks by dataset `src` and optional partition column; each benchmark constructs a different SQL union strategy and measures `SELECT COUNT(*)` over the result.
- Risks: benchmark only counts rows, so it measures parser/planner/scan overhead for a trivial aggregation rather than downstream consumer cost; `groupid` path assumes partition columns are numeric (`NUM`); source grouping key is only `dataset.src`, so datasets sharing SQL text but differing semantics outside `filter.col` may collapse together.
- Study notes: `buildUnionQuery` exists specifically to avoid parser stress from extremely large `UNION ALL` chains.

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/benchmark_tab.ts`
- Purpose: area-selection tab UI that triggers and displays aggregation benchmark results.
- Important symbols: `formatApproach`, `formatMs`, `BenchmarkTable`, and exported `createBenchmarkTab`.
- Dependencies/integration: uses `AsyncLimiter` to serialize benchmark runs, `AreaSelectionTab` API, `runBenchmarks`, and UI widgets (`Button`, `EmptyState`, `Spinner`).
- Behavior: resets cached results when the area selection changes; renders one of three states: prompt to run, loading spinner, or results table.
- Risks: `isLoading` and `results` are plain closure variables, so correctness depends on redraws caused by the limiter/task completion path; benchmark is run against `selection.tracks` only, not time range.
- Study notes: tab is intentionally lightweight; benchmarking logic is fully delegated to `benchmark.ts`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/index.ts`
- Purpose: minimal plugin wrapper that registers the benchmark tab on trace load.
- Important symbols: plugin ID `dev.perfetto.AggregationBenchmark`; `onTraceLoad` calls `ctx.selection.registerAreaSelectionTab(createBenchmarkTab(ctx))`.
- Dependencies/integration: depends only on the selection API and the tab factory.
- Risks: none beyond whatever `createBenchmarkTab` does.
- Study notes: this file is pure plugin wiring.

## `sources/perfetto/ui/src/plugins/dev.perfetto.AutoPinAndExpandTracks/index.ts`
- Purpose: plugin for saving/restoring pinned tracks, named pinned-track sets, import/export, and URL-param-driven auto expansion/pinning on startup.
- Important symbols: `PLUGIN_ID`, storage keys, URL params, zod schemas for persisted/imported track sets, and core methods `processUrlParameters`, `restoreTracks`, `calculateSimilarityScore`, `toSavedTrack`.
- Dependencies/integration: hooks into app activation (`onActivate`) to parse route args and install a hidden file input; registers multiple trace commands; uses `TrackNode`, `Track`, omnibox prompts, localStorage, and track pin/expand APIs.
- Behavior: saved track identity is fuzzy, based on track/group names, plugin ID, track kinds, and main-thread status; import/export serializes named sets as JSON.
- Risks: URL parameters are treated as raw regex prefixes via `new RegExp('^' + prefix)`, so special characters are not escaped; restore matching is heuristic and may pin the wrong track when names are similar; import uses `alert`/`JSON.parse` directly and trusts browser DOM availability.
- Study notes: `removeNumbers` is the main cross-trace fallback, allowing PID-insensitive matching of process-like group names.

## `sources/perfetto/ui/src/plugins/dev.perfetto.BookmarkletApi/index.ts`
- Purpose: exposes the current `App` or `Trace` context on `window.ctx` for bookmarklet/debugging access.
- Important symbols: global `Window.ctx` declaration; static `bookmarkletPluginCtx`; `onActivate` stores app-level context; `onTraceLoad` swaps `window.ctx` to the current trace and restores app context on trace disposal.
- Dependencies/integration: depends on plugin lifecycle and `trace.trash.defer`.
- Risks: intentionally exposes powerful internal objects globally, so it is a developer/debug plugin rather than something suitable for hardened builds.
- Study notes: minimal, but important for understanding ad hoc external scripting hooks.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Chaos/index.ts`
- Purpose: developer chaos-testing plugin that intentionally triggers crashes, invalid queries, bad debug tracks, and never-ending tasks.
- Important symbols: commands `CrashNow`, `CrashNowQuery`, `AddCrashingDebugTrack`, and `StartIndefiniteTask`.
- Dependencies/integration: app/trace command registries, `addDebugSliceTrack`, and `taskTracker`.
- Risks: all behavior is intentionally disruptive; useful only in debug/dev environments.
- Study notes: serves as a failure-injection harness for UI robustness and error-path testing.

## `sources/perfetto/ui/src/plugins/dev.perfetto.CoarseCpu/index.ts`
- Purpose: registers coarse `/proc/stat` CPU time counter tracks grouped by metric under the standard CPU group.
- Important symbols: `METRICS` maps `cpustat_key` values to display names, sort order, and help blurbs; `renderDescription` links to the `proc_stat(5)` man page; plugin declares dependencies on `StandardGroupsPlugin` and `TraceProcessorTrackPlugin`.
- Dependencies/integration: queries `counter_track`, `_counter_track_summary`, and `cpu`; creates `TraceProcessorCounterTrack` renderers; inserts tracks into the standard CPU workspace group.
- Behavior: groups all tracks for a metric under a summary `TrackNode`, names per-CPU tracks with the `Cpu` formatter, and renders counters in `delta` mode.
- Risks: `assertExists(METRICS[metric])` will throw if trace data contains an unexpected `cpustat_key`; SQL depends on `viz.summary.counters` module availability.
- Study notes: this is a derived-track plugin rather than a custom renderer; most logic is around discovery and grouping.

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuFreq/cpu_freq_track.ts`
- Purpose: custom renderer for CPU frequency tracks with optional idle overlay, mipmap-backed querying, hover tooltips, and efficient step-area drawing.
- Important symbols: `Data` holds fetched arrays and prebuilt `StepAreaBuffers`; `MipmapTables` abstracts temporary freq/idle virtual tables; `Config` wires track IDs and max Y value; `CpuFreqTrack` uses `QuerySlot`, `SerialTaskQueue`, `BufferedBounds`, and `AsyncDisposableStack`.
- Dependencies/integration: heavy integration with Perfetto engine SQL helpers (`createView`, `createPerfettoTable`, `createVirtualTable`), counter mipmap virtual tables, `Trace.taskTracker`, canvas renderer APIs, and `SliceTrack`-adjacent track interfaces.
- Behavior: builds intervalized frequency and idle tables, joins them if idle exists, materializes mipmaps, fetches min/max/last buckets at power-of-two resolution, then renders a step-area chart with hover highlighting and checkerboarding for unloaded regions.
- Risks: `assertTrue(BIMath.popcount(resolution) === 1)` assumes callers always provide power-of-two resolution; large fetched windows still allocate several typed arrays per query; hover computations rely on cached data coverage and may stale until redraw.
- Study notes: this is the most performance-sensitive file in the subset; the main design is “query once into typed buffers, render many times.”

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuFreq/index.ts`
- Purpose: discovers CPU frequency and matching idle tracks, computes global max frequency, and registers one `CpuFreqTrack` per CPU under a “CPU Frequency” group.
- Important symbols: two SQL queries for track discovery and maximum frequency; `CpuFreqTrack` instantiation with `freqTrackId`, optional `idleTrackId`, and global `maximumValue`.
- Dependencies/integration: depends on `cpu_counter_track`, `counter`, `_counter_track_summary`, `CpuFreqTrack`, `TrackNode`, `Cpu`, and documentation link widget helpers.
- Behavior: groups all frequency tracks in a summary node with `sortOrder: -40`; description links to Perfetto CPU frequency docs.
- Risks: global max frequency forces all tracks to share the same y-scale, which aids comparison but can flatten low-range traces; no plugin dependency declaration, so it assumes required tables are present directly.
- Study notes: plugin is simple because the renderer file owns nearly all complexity.

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/cpu_profile_track.ts`
- Purpose: small adapter that configures the generic profiling-track factory for CPU profile stack samples.
- Important symbols: exported `createCpuProfileTrack`; `SourceDataset` over `cpu_profile_stack_sample`; `callsiteQuery` restricted by exact timestamp and `utid`.
- Dependencies/integration: delegates to `createProfilingTrack` in `profiling_track.ts` and uses `FlamegraphState` persistence hooks from the caller.
- Risks: sample details panel fetches by exact `ts` and `utid`, so duplicate samples at the same timestamp are intentionally aggregated only through the downstream callsite query.
- Study notes: this file demonstrates the intended reuse shape for the generic profiling-track infrastructure.

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/index.ts`
- Purpose: CPU profile plugin that discovers per-thread CPU stack sample data, registers tracks, exposes an area-selection flamegraph tab, and auto-selects a sample-bearing track on trace ready.
- Important symbols: `CPU_PROFILE_TRACK_KIND`; zod-backed `CPU_PROFILE_PLUGIN_STATE_SCHEMA`; `createAreaSelectionTab`; `computeCpuProfileFlamegraph`; helper `selectCpuProfileCallsite`.
- Dependencies/integration: depends on `ProcessThreadGroupsPlugin`, `createCpuProfileTrack`, `metricsFromTableOrSubquery`, `FlamegraphPanel`, selection APIs, `Store`, and engine tables `cpu_profile_stack_sample`, `thread`.
- Behavior: each discovered `utid` gets a track under its process/thread group; area selections over those tracks produce a flamegraph aggregated over the selected time window and chosen UTIDs.
- Risks: `computeCpuProfileFlamegraph` interpolates selected UTIDs and timestamps directly into SQL; if selection includes many tracks, `IN (...)` can grow large; `selectCpuProfileCallsite` forces an initial area selection, which may be surprising UX.
- Study notes: plugin keeps separate persisted flamegraph state for area-selection view and per-track details panels.

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/profiling_track.ts`
- Purpose: generic factory for profiling sample tracks and their flamegraph-backed details panels.
- Important symbols: `ProfilingTrackConfig` defines required dataset/query/module/label hooks; `createProfilingTrack` builds a `SliceTrack`; `renderProfilingDetailsPanel` wraps `FlamegraphPanel` in `DetailsShell` and `FlamegraphProfile`.
- Dependencies/integration: uses `SliceTrack.create`, `metricsFromTableOrSubquery`, `getColorForSample`, `Flamegraph`, `FLAMEGRAPH_STATE_SCHEMA`, `Timestamp`, and the provided `SourceDataset`.
- Behavior: each clicked sample opens a flamegraph based on `config.callsiteQuery(ts)`; if no persisted flamegraph state exists, it creates and stores a default state once.
- Risks: SQL snippets come from config callbacks and are interpolated directly into the details query; details panel `serialization.state` is explicitly `undefined`, relying on newer plugin-level persistence instead.
- Study notes: this is an abstraction point for multiple profiling modalities, not just CPU profiles.

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuidleTimeInState/index.ts`
- Purpose: registers counter tracks for aggregate and per-CPU idle residency percentages by idle state.
- Important symbols: helper `addCounterTrack`, plus `addIdleStateTrack` and `addPerCpuIdleStateTrack`; plugin depends on `StandardGroupsPlugin`.
- Dependencies/integration: includes SQL module `linux.cpu.idle_time_in_state`, queries `linux_cpu_idle_time_in_state_counters` and `linux_per_cpu_idle_time_in_state_counters`, and creates materialized `CounterTrack`s inserted under standard CPU groups.
- Behavior: two summary groups are created, one for aggregate state percentages and one for per-CPU state percentages, each only added if child tracks exist.
- Risks: state names are interpolated directly into SQL string literals; track creation is awaited sequentially, which is simpler but potentially slower with many states/CPUs.
- Study notes: the plugin exposes derived metric tables as ordinary counter tracks with fixed 0–100 percent bounds.

## `sources/perfetto/ui/src/plugins/dev.perfetto.CriticalPath/index.ts`
- Purpose: developer plugin that exposes critical-path analysis commands over selected thread-state data or area selections, producing debug slice tracks or query tabs.
- Important symbols: command IDs including exported `CRITICAL_PATH_CMD` and `CRITICAL_PATH_LITE_CMD`; helper functions `getFirstUtidOfSelectionOrVisibleWindow`, `getThreadInfoForUtidOrSelection`, `getUtid`, and modal error helpers.
- Dependencies/integration: depends on thread info helpers, `addDebugSliceTrack`, selection APIs, `THREAD_STATE_TRACK_KIND`, `QueryPagePlugin`, exposed command constants, and Perfetto SQL modules `sched.thread_executing_span` / `sched.thread_executing_span_with_slice`.
- Behavior: commands either inspect the current selected track event/area or accept an explicit `utid` argument; “lite” versions render thread/process names, full versions render slice names/table names, and pprof version opens a query-results tab.
- Risks: command implementations mix `await` and `.then(...)`, so failures in chained query/add-track paths may be less explicit; `_critical_path_stack` and `_thread_executing_span_critical_path_graph` usage is hard-coded and assumes module APIs stay stable; one query literal includes `"criical_path"` typo, likely intentional only as an internal graph name but worth checking.
- Study notes: this file is mostly command glue around built-in SQL modules rather than implementing critical-path logic itself.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/clipboard_operations.ts`
- Purpose: copy/paste support for Data Explorer query-builder nodes, including relative layout preservation and restoration of internal connections.
- Important symbols: `ClipboardEntry`, `ClipboardConnection`, `ClipboardResult`; `copySelectedNodes`; `pasteClipboardNodes`.
- Dependencies/integration: depends on `QueryNode` cloning, `getAllNodes`, and `addConnection` from graph utilities. Operates on narrow `CopyableState`/`PastableState` subsets rather than full app state.
- Behavior: copy gathers selected nodes, computes relative positions from the top-left selected node, notes whether each node is docked, and records only connections where both endpoints are selected; paste reclones nodes, offsets undocked layouts by `(50, 50)`, restores saved connections, appends roots, and selects only pasted nodes.
- Risks: pasted nodes are always added to `rootNodes`, so hierarchical/docked parent-child placement is only approximated through missing layout entries; relative positions default to `(0,0)` for nodes without layout, which can collapse multiple docked nodes conceptually.
- Study notes: the logic assumes `QueryNode.clone()` produces fresh IDs; that invariant is tested in the unit file.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/clipboard_operations_unittest.ts`
- Purpose: unit tests for clipboard copy/paste behavior in the Data Explorer query builder.
- Important symbols: covers empty selection/clipboard cases, relative position calculation, docked-node handling, cloning semantics, primary/secondary connection capture, layout offsetting, multiple pastes, connection restoration, and preservation of existing layouts.
- Dependencies/integration: uses Jest-style `describe/it/expect`, `createMockNode`, `connectNodes`, real `TableSourceNode` for clone-ID behavior, and mocked `Trace`/`SqlModules`.
- Risks: tests validate structural behavior but not integration with the full graph UI/store; ordering expectations assume `getAllNodes` and root-node iteration remain stable.
- Study notes: the test suite documents the intended semantics better than the implementation comments in a few places, especially around docked nodes and repeat pastes.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard.scss`
- Purpose: stylesheet for the Data Explorer dashboard canvas, side panels, filter bar, draggable/resizable chart cards, divider rows, and settings UI.
- Important symbols/configuration: root `.pf-dashboard`; CSS variables `--pf-grid-cell-size` and `--pf-grid-margin-px` define the snap grid; includes variants like `__canvas--no-dots`, `__chart--dragging`, and `__divider--dragging`.
- Dependencies/integration: imported by the dashboard feature elsewhere; relies on theme variables and shared widget class names (`.pf-icon`, `.pf-button`, resize-handle classes).
- Risks: many layout assumptions are tightly coupled to `dashboard.ts` inline positioning math, especially divider height, grid background alignment, and side-panel widths.
- Study notes: this file is essential to understanding the dashboard UX because much of the behavior is visual-state-driven rather than component-state-driven.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard.ts`
- Purpose: main dashboard UI component for arranging charts/labels/dividers on a grid canvas, managing side panels, brushing filter chips, drag/resize interactions, and chart editing.
- Important symbols: `Dashboard` class; local panel state (`activePanel`, `editingChart`, `settings`); drag state (`draggingItemId`, `tempPositions`, `lastDragEndTime`); render helpers for add/data/linked/edit/settings panels, filter bar, chart cards, labels, dividers, and shared item wrapper.
- Dependencies/integration: consumes `DashboardItem`/`DashboardDataSource`/brush-filter helpers from `dashboard_registry.ts`, `DashboardChartView`, chart config/type helpers, numerous shared widgets, and Mithril redraw behavior.
- Behavior: grid sizing is derived from canvas width using a `ResizeObserver`; charts can be renamed, reassigned to another source, edited via popup/panel, resized with overlap checks, and dragged to nearest non-overlapping grid slots; brush filters are summarized and removable from a horizontal bar.
- Risks: heavy reliance on mutable component fields and redraw timing makes interaction state subtle; overlap logic treats adjacency as collision, which is intentional but easy to misread; direct mutation of `settings` and other fields relies on Mithril redraw side effects; drag logic reads latest attrs from `this.latestAttrs` to avoid stale closures.
- Study notes: this file is the orchestration layer; actual chart querying/rendering is delegated to `DashboardChartView`, and persistent layout semantics come from `dashboard_registry.ts`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_chart_view.ts`
- Purpose: renders a single dashboard chart from an exported data source, including on-demand source execution, loader caching, filter-to-SQL translation, and adapter glue for chart widgets.
- Important symbols: `DashboardChartViewAttrs`; internal `DashboardChartAdapter` implementing `ChartColumnProvider`; `ensureLoader`; `buildWhereClause`; exported `createDefaultChartConfig`.
- Dependencies/integration: depends on chart renderer infrastructure (`createChartLoaders`, `renderChartByType`, `disposeChartLoaders`, cache-key builder), dashboard registry types, SQL-type helpers, and source metadata including optional `requestExecution`.
- Behavior: if `source.tableName` is missing, it triggers `requestExecution()` once and shows a loading empty state; for valid sources it builds/caches loaders keyed by table name, chart config, and serialized filters; driver charts intentionally skip applying brush filters to their own SQL.
- Risks: `buildWhereClause` manually escapes single quotes for string equality values but otherwise emits raw identifiers/values, so safety depends on trusted column names and source-generated filter values; cache invalidation is per-chart ID and derived key only; adapter propagates filters across linked sources by column name, which can create surprising coupling if identical names mean different semantics.
- Study notes: this file defines the dashboard’s cross-source brushing semantics as much as its rendering path.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_registry.ts`
- Purpose: shared data model and helper utilities for dashboard sources, items, layout, driver/consumer relationships, serialization, and exported-source registry.
- Important symbols: `DashboardDataSource`, `DashboardChart`, `DashboardLabel`, `DashboardDivider`, `DashboardItem`, brush-filter type, layout constants (`GRID_COLUMNS`, spans, `GRID_MARGIN`), global singleton `dashboardRegistry`, and helpers like `getDriversOf`, `getConsumersOf`, `isDriverChart`, `getLinkedSourceNodeIds`, `checkOverlap`, `findNonOverlappingPosition`, `validateDashboardItems`, `parseBrushFilters`.
- Dependencies/integration: pure model/helper layer used by dashboard UI and source-publishing nodes; `ChartConfig` comes from query-builder visualization nodes.
- Behavior: divider items have `DIVIDER_ROW_SPAN = 0` and partition the dashboard into “driver” and “consumer” chart segments; overlap detection intentionally enforces a one-cell gap by using strict `<` comparisons against expanded bounds.
- Risks: the exported-source pool is a global singleton, so lifecycle cleanup must be done carefully elsewhere; cross-source linking is based only on identical column names; validation functions are shallow and mostly structural.
- Study notes: this file is the best place to understand dashboard persistence and the semantic meaning of divider placement.
