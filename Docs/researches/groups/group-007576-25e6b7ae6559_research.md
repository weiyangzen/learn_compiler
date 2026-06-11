## `sources/perfetto/ui/src/components/details/sql_table_tab.ts`
- Purpose: opens an ephemeral “Table” details tab around `SqlTableState`, then lets the user branch into pivot, bar-chart, and histogram sub-tabs from selected columns.
- Important symbols: `AddSqlTableTabParams`, `addLegacyTableTab()`, private `SqlTableTab` class, `BarChartTabState`, `HistogramTabState`, `tableMenuItems()`, `getTableButtons()`.
- Dependencies/integration: resolves table metadata with `resolveTableDefinition`, renders `SqlTable`/`PivotTable`, uses `buildSqlQuery()` plus `SQLBarChartLoader`/`SQLHistogramLoader`, and reuses `AddDebugTrackMenu` plus `addEphemeralTab()` for navigation/debug workflows.
- Risks/study notes: chart loaders are disposed on query change/close but this tab class has no explicit unmount cleanup shown; histogram availability is gated by `isQuantitativeType()` but `undefined` column type is treated as allowed; bar-chart brushing converts `'(null)'` labels back to SQL `null` via `StandardFilters.valueIsOneOf()`.

## `sources/perfetto/ui/src/components/details/thread_details_tab.ts`
- Purpose: small Mithril `Tab` wrapper that shows thread metadata in a standard details shell.
- Important symbols: `ThreadDetailsTab`, constructor-built `Details` schema for `thread`, fields for `tid`, `name`, `upid` reference, main-thread flag, start/end timestamps, and `machine_id`.
- Dependencies/integration: relies on generic SQL details widgets (`Details`, `DetailsSchema`) and `DetailsShell`/`GridLayout`/`Section` for layout.
- Risks/study notes: title prefers externally supplied `tid`; otherwise it falls back to `utid`, matching the TODO that the UI still depends on caller-supplied identifiers instead of deriving them from loaded data.

## `sources/perfetto/ui/src/components/details/thread_slice_details_tab.ts`
- Purpose: full slice details panel for thread slices, combining core slice info, thread-state breakdown, flow relationships, arguments, inline duration distribution, and contextual actions.
- Important symbols: `ITEMS` context-menu registry, `ThreadSliceDetailsPanel`, `TrackEventDetailsPanelSection`, `renderPrecedingFlows()`, `renderFollowingFlows()`, `renderDistribution()`, scope picker, distribution gating via `distributionLoaded`.
- Dependencies/integration: loads slice data with `getSlice()`, thread-state breakdown with `breakDownIntervalByThreadState()`, uses `extensions.addLegacySqlTableTab()` / `extensions.addDebugSliceTrack()`, integrates `DistributionSummary`/`openDistributionTab()`, and consumes `TraceImpl.flows`.
- Risks/study notes: `load()` has no visible cancellation/race protection if selection changes mid-flight; the “whole trace” dataset is cached after first lookup and not recomputed; binder contextual action injects Perfetto modules and then constructs a debug slice track from a hard-coded SQL union.

## `sources/perfetto/ui/src/components/details/thread_state.ts`
- Purpose: computes and renders a hierarchical breakdown of a time interval by thread state, cluster type, CPU, and blocked function.
- Important symbols: internal `Node` tree, `BreakdownByThreadState`, `breakDownIntervalByThreadState()`, `BreakdownByThreadStateTreeNode`.
- Dependencies/integration: queries `sched_time_in_state_and_cpu_for_thread_in_interval(...)` plus Perfetto modules `sched.time_in_state`, `sched.states`, and `android.cpu.cluster_type`; renders with `TreeNode` and `DurationWidget`.
- Risks/study notes: child ordering follows query/insertion order, not explicit sorting; percentage math converts bigint durations to JS `Number`, which can lose precision on very large totals.

## `sources/perfetto/ui/src/components/distribution_panel.scss`
- Purpose: styles the reusable histogram/stat summary and the two-pane distribution panel layout.
- Important symbols/configuration: `.pf-distribution-summary`, `.pf-distribution-panel`, gated placeholder overlay classes, inline slice-distribution link/scope picker styles, section-title help icon styling.
- Dependencies/integration: assumes `DetailsShell` fill-height layout and a `DataGrid` pane that needs its own scrolling.
- Risks/study notes: uses `:has(...)` to suppress shell scrolling when embedding the panel, so browser support for that selector matters.

## `sources/perfetto/ui/src/components/distribution_panel.ts`
- Purpose: reusable distribution UI for “instances + histogram + summary stats” over a `Dataset`, with optional equality filtering and brush-linked filtering.
- Important symbols: `DistributionSummary`, `DistributionPanel`, `openDistributionTab()`, `helpIcon()`, `renderDistributionPlaceholder()`, `titleWithHelp()`, `computeNiceBuckets()`, `fetchBounds()`, `fetchStats()`.
- Dependencies/integration: materializes dataset queries with `createPerfettoTable()`, uses `QuerySlot`, `SQLHistogramLoader`, `DataGrid`/`SQLDataSource`, `HistogramSvg`, and `trace.selection.selectSqlEvent()` for instance navigation.
- Risks/study notes: `buildSourceQuery()` inlines equality filters as SQL literals; `toNumericId()` converts bigint ids to JS numbers; `requiredSchema()` trusts `dataset.schema[col]` to exist. The main optimization is sharing one materialized table between the histogram summary and the instances grid.

## `sources/perfetto/ui/src/components/extensions.ts`
- Purpose: mutable injection point for a small extension API used to break circular dependencies between tracks, tabs, and context actions.
- Important symbols: `ExtensionApi`, exported `extensions` singleton, `configureExtensions()`.
- Dependencies/integration: wires together debug track creation, legacy SQL table tabs, and visualized arg tracks without direct imports at all call sites.
- Risks/study notes: consumers assume `extensions` has been configured before use; there is no defensive fallback if it is still `undefined`.

## `sources/perfetto/ui/src/components/flamegraph_panel.ts`
- Purpose: Mithril lifecycle wrapper around `QueryFlamegraph` so callers can render flamegraphs without manually managing async disposal.
- Important symbols: `FlamegraphPanelAttrs`, `FlamegraphPanel`, `lastTrace`, `lastDeps`.
- Dependencies/integration: constructs `QueryFlamegraph`, forwards `metrics`, `state`, and `onStateChange`, and optionally holds `AsyncDisposable` dependencies alive.
- Risks/study notes: instance recreation is keyed by `trace` identity and `dependencies` array identity, so logically identical but newly allocated arrays trigger disposal/rebuild.

## `sources/perfetto/ui/src/components/flamegraph_profile.scss`
- Purpose: styles the flamegraph profile container and a `.selected` text area.
- Important symbols/configuration: `.pf-flamegraph-profile` uses `position: relative` specifically so absolutely positioned local modal dialogs anchor correctly.
- Dependencies/integration: meant to wrap other flamegraph content rather than define behavior.
- Risks/study notes: no logic; purely layout/styling.

## `sources/perfetto/ui/src/components/flamegraph_profile.ts`
- Purpose: trivial component that wraps children in `.pf-flamegraph-profile`.
- Important symbols: `FlamegraphProfile`.
- Dependencies/integration: pairs with `flamegraph_profile.scss`.
- Risks/study notes: no state or cleanup; effectively a styled container.

## `sources/perfetto/ui/src/components/gpu.ts`
- Purpose: value object for GPU identity/display/sort logic.
- Important symbols: `Gpu`, `displayName`, `maybeMachineLabel()`, `sortOrder`, `toString()`, `MAX_GPUS_PER_MACHINE = 256`.
- Dependencies/integration: uses `maybeMachineLabel()` from public utils to append machine context in multi-machine traces.
- Risks/study notes: `sortOrder` assumes per-machine GPU ids stay within the `256` bucket width; `displayName` uses truthiness, so empty-string names fall back to `GPU <id>`.

## `sources/perfetto/ui/src/components/gpu_unittest.ts`
- Purpose: unit tests for `Gpu.displayName` and `Gpu.sortOrder`.
- Important symbols: test coverage for named vs unnamed GPUs and machine-first ordering.
- Dependencies/integration: exercises only `Gpu`.
- Risks/study notes: one test name says “empty string name uses empty string” but the assertion expects fallback `GPU 0`; the behavior and test body agree, but the description is stale.

## `sources/perfetto/ui/src/components/json_settings_editor.scss`
- Purpose: styles a fixed-width JSON settings editor with editor, error, and action sections.
- Important symbols/configuration: `.pf-json-settings-editor`, `__editor`, `__error`, `__actions`.
- Dependencies/integration: imports the shared theme stylesheet.
- Risks/study notes: fixed `width: 500px` may constrain embedding flexibility.

## `sources/perfetto/ui/src/components/json_settings_editor.ts`
- Purpose: generic JSON editor for a typed `Setting<T>`, with Zod schema validation plus optional business-rule validation.
- Important symbols: `JsonSettingsEditorOptions<T>`, `JsonSettingsEditor<T>`, `validateAndSetError()`, `handleSave()`, `isSaveDisabled()`.
- Dependencies/integration: uses `Editor`, `Callout`, `Button`, `Setting<T>`, and `zod` parsing.
- Risks/study notes: `initializeTextValue()` only populates text once per editor instance, so external setting changes or reusing one editor for a different setting will not auto-refresh the buffer; save state is string-diff based, not semantic-diff based.

## `sources/perfetto/ui/src/components/query_flamegraph.ts`
- Purpose: converts SQL-defined hierarchical metrics into `FlamegraphQueryData`, including filter application, stack hiding/showing, pivot/bottom-up transforms, node property aggregation, and layout.
- Important symbols: `QueryFlamegraphMetric`, `metricsFromTableOrSubquery()`, `QueryFlamegraph`, `computeFlamegraphTree()`, `makeSqlFilter()`, `getPivotFilter()`, `computeGroupedAggExprs()`.
- Dependencies/integration: heavy use of temp Perfetto tables/indexes and `viz.flamegraph` module macros; also depends on `AsyncLimiter`, `AsyncDisposableStack`, `SharedAsyncDisposable`, `Monitor`, and the `Flamegraph` widget contract.
- Risks/study notes: filter semantics are SQL `LIKE`-based, not regex-based; large metrics are fully materialized and reindexed, so expensive sources can be costly; properties from aggregated columns are surfaced as display strings only. `Monitor` invalidation is based on identity changes of `metrics`/`state`.

## `sources/perfetto/ui/src/components/query_table/queries.ts`
- Purpose: helper for running arbitrary SQL and returning a table-friendly `QueryResponse` with dynamic columns and rows.
- Important symbols: `QueryResponse`, `runQueryForQueryTable()`.
- Dependencies/integration: uses `engine.tryQuery()` and generic row iteration over unknown schemas.
- Risks/study notes: despite the comment mentioning old 10k-row truncation behavior, this implementation accumulates all returned rows in memory; errors are captured in the response instead of thrown.

## `sources/perfetto/ui/src/components/query_table/query_table.scss`
- Purpose: styles the query-table panel shell, id-table selector, and query error output.
- Important symbols/configuration: `.pf-query-panel`, `__id-table-select`, `__query-error`.
- Dependencies/integration: expects shared theme variables for muted text and danger colors.
- Risks/study notes: no behavior; purely presentational.

## `sources/perfetto/ui/src/components/related_events/arrow_visualiser.ts`
- Purpose: draws curved arrows between related events across tracks, optionally targeting slice depth centers.
- Important symbols: `ArrowPoint`, `ArrowConnection`, `ArrowVisualiser.draw()`, `getYCoordinate()`.
- Dependencies/integration: uses `drawBezierArrow()`, `TimeScale`, current rendered `TrackBounds`, and optional `renderer.getSliceVerticalBounds(depth)` from track renderers.
- Risks/study notes: only connections whose start and end tracks are currently rendered are drawn; no explicit clipping/culling beyond that; depth lookup silently falls back to track center if unsupported.

## `sources/perfetto/ui/src/components/related_events/related_events_overlay.ts`
- Purpose: `Overlay` adapter that renders related-event arrows over the timeline.
- Important symbols: `RelatedEventsOverlay`, constructor-injected `getConnections()` callback.
- Dependencies/integration: delegates all drawing to `ArrowVisualiser`.
- Risks/study notes: connection computation happens on every overlay render via callback; no caching is shown here.

## `sources/perfetto/ui/src/components/related_events/utils.ts`
- Purpose: helper utilities for relation overlays and pinned-track management.
- Important symbols: `getTrackUriForTrackId()`, `enrichDepths()`, `TrackPinningManager`, internal `RELATION_SCHEMA`.
- Dependencies/integration: uses `UnionDatasetWithLineage` to query multiple track datasets at once, trace track registries/workspace APIs for uri lookup and pinning.
- Risks/study notes: `enrichDepths()` mutates caller-provided target objects in place and swallows failures with `console.error`; it assumes unioned datasets expose `id` and `depth`. `TrackPinningManager` carefully only unpins tracks it pinned itself.

## `sources/perfetto/ui/src/components/sql_utils/args.ts`
- Purpose: typed helpers for parsing JSON arg sets from trace processor.
- Important symbols: `ArgValue`, recursive `Args`/`ArgsDict`, `parseArgs()`, `getArgs()`.
- Dependencies/integration: relies on `__intrinsic_arg_set_to_json(...)` and `parseJsonWithBigints()`.
- Risks/study notes: no schema validation beyond JSON parsing; missing/null arg sets normalize to `{}`.

## `sources/perfetto/ui/src/components/sql_utils/core_types.ts`
- Purpose: branded numeric aliases for Perfetto ids and helper cast functions.
- Important symbols: `Upid`, `Utid`, `SliceSqlId`, `SchedSqlId`, `ThreadStateSqlId`, `ArgSetId`, `ArgsId`, and `asXxx()` helpers.
- Dependencies/integration: uses the generic `Brand` utility for compile-time type separation.
- Risks/study notes: these are unchecked casts at runtime; they prevent accidental mixing in TypeScript but do not validate values.

## `sources/perfetto/ui/src/components/sql_utils/layout.ts`
- Purpose: SQL string generator for adding `internal_layout(...) OVER (...) AS depth` to a source query.
- Important symbols: `GenerateSqlArgs`, `generateSqlWithInternalLayout()`.
- Dependencies/integration: designed for tracks/tables that need Perfetto’s internal slice layout window function.
- Risks/study notes: all SQL fragments are interpolated raw; caller must provide valid/escaped expressions, partition clause, and ordering.

## `sources/perfetto/ui/src/components/sql_utils/process.ts`
- Purpose: fetches process metadata and formats process display names.
- Important symbols: `ProcessInfo`, `getProcessInfo()`, `getProcessName()`, internal `getDisplayName()`.
- Dependencies/integration: queries `process` plus `android.process_metadata` and uses `fromNumNull()`.
- Risks/study notes: TODO acknowledges N+1 querying potential; display formatting is `name [pid]` when both are present, pid-only otherwise.

## `sources/perfetto/ui/src/components/sql_utils/sched.ts`
- Purpose: loads `sched` rows into typed objects and optionally recovers wakeup provenance.
- Important symbols: `Sched`, `SchedWakeupInfo`, `getSchedFromConstraints()`, `getSched()`, `getSchedWakeupInfo()`.
- Dependencies/integration: joins `sched` against `thread_state`, pulls thread metadata via `getThreadInfo()`, and asks `getThreadState()` for waker details.
- Risks/study notes: each row awaits `getThreadInfo()`, so bulk calls can be expensive; wakeup inference intentionally excludes interrupt-context wakeups because CPU recovery is unreliable there.

## `sources/perfetto/ui/src/components/sql_utils/slice.ts`
- Purpose: loads slice rows, enriches them with thread/process/args metadata, and can reconstruct descendant trees.
- Important symbols: `SliceDetails`, `getSliceFromConstraints()`, `getSlice()`, `SliceTreeNode`, `getDescendantSliceTree()`, `getUtidAndUpid()`.
- Dependencies/integration: queries `slice`, resolves track-linked `utid`/`upid` via `track.dimension_arg_set_id`, and calls `getArgs()`, `getThreadInfo()`, `getProcessInfo()`.
- Risks/study notes: enrichment is query-heavy and per-row async; descendant-tree assembly assumes parent slices are present in the filtered descendant set; negative duration slices skip the upper-bound time filter.

## `sources/perfetto/ui/src/components/sql_utils/thread.ts`
- Purpose: loads thread metadata and produces thread/process display strings.
- Important symbols: `ThreadInfo`, `getThreadInfo()`, `getThreadName()`, `getFullThreadName()`.
- Dependencies/integration: queries `thread`, then optionally calls `getProcessInfo()` and `getProcessName()`.
- Risks/study notes: bulk use also suffers from per-row process lookups; `getFullThreadName()` simply concatenates thread and process names if process metadata exists.

## `sources/perfetto/ui/src/components/sql_utils/thread_state.ts`
- Purpose: translates and loads `thread_state` rows into a richer UI-friendly structure.
- Important symbols: `translateState()`, `ThreadState`, `getThreadStateFromConstraints()`, `getThreadState()`, kernel-state translation map.
- Dependencies/integration: joins `thread_state` to `sched` on `(utid, ts)`, uses `constraintsToQuerySuffix()`, and enriches rows with `getThreadInfo()`.
- Risks/study notes: unknown state codes fall back imperfectly through the translation path; row enrichment is N+1; wakeup/context metadata is surfaced but not normalized beyond basic numeric conversions.

## `sources/perfetto/ui/src/components/time_utils.scss`
- Purpose: styles timestamp/timecode fragments so visual spacing does not become literal copied spaces.
- Important symbols/configuration: `.pf-timecode-*` fragment classes and button spacing.
- Dependencies/integration: imported by `time_utils.ts`.
- Risks/study notes: styling-only file.

## `sources/perfetto/ui/src/components/time_utils.ts`
- Purpose: renders timecodes and formats durations according to trace timeline settings.
- Important symbols: `renderTimecode()`, `formatDuration()`, internal `renderFormattedDuration()`.
- Dependencies/integration: depends on `Trace.timeline.timestampFormat` and `durationPrecision`, plus `Duration`/`Time` helpers and public timeline enums.
- Risks/study notes: exhaustive `switch` statements throw on unexpected enum values; “UTC/TraceTz/Timecode/CustomTimezone” duration formatting all route through the same duration-precision branch.

## `sources/perfetto/ui/src/components/track_settings_renderer.ts`
- Purpose: very thin adapter that delegates track-setting rendering to a descriptor.
- Important symbols: `renderTrackSettingMenu()`.
- Dependencies/integration: depends entirely on `TrackSettingDescriptor.render(...)`.
- Risks/study notes: no additional type inference or fallback logic exists despite the file comment implying “default rendering”; callers must supply descriptors that already know how to render themselves.

## `sources/perfetto/ui/src/components/tracks/add_debug_track_menu.ts`
- Purpose: popup form for mapping query-result columns into new debug slice or counter tracks.
- Important symbols: `AddDebugTrackMenu`, `chooseDefaultColumn()`, `ConfigurationOptions`, `createTracks()`, slice/counter-specific option renderers.
- Dependencies/integration: uses form widgets, `addDebugSliceTrack()`, `addDebugCounterTrack()`, and available query columns passed in from calling tabs/panels.
- Risks/study notes: column defaulting is heuristic (exact name or `_suffix` match); empty track names are allowed; duration may default to literal `'0'` so slice tracks can be created from point events without a `dur` column.

## `sources/perfetto/ui/src/components/tracks/breakdown_tracks.ts`
- Purpose: programmatically builds a hierarchy of aggregation counter tracks and optional child slice/pivot tracks from SQL dimensions.
- Important symbols: `BreakdownTrackAggType`, `BreakdownTracks`, `BreakdownTrackSqlInfo`, `createTracks()`, `createBreakdownHierarchy()`, `createCounterTrackNode()`, `createSliceTrackNode()`.
- Dependencies/integration: creates `CounterTrack` and `SliceTrack` renderers, registers workspace `TrackNode`s, optionally loads Perfetto modules, and for non-`COUNT` aggregation defines helper SQL function/table state.
- Risks/study notes: dynamic SQL is pervasive; filter clauses are built from stringified values and can produce invalid `column = ` fragments if a filter value is absent; per-dimension hierarchy order is exactly `aggregation.columns`, then `slice.columns`, then `pivot.columns`.

## `sources/perfetto/ui/src/components/tracks/buffered_bounds.ts`
- Purpose: caches an expanded/quantized fetch window around the visible timeline span so panning does not force constant refetches.
- Important symbols: `BufferedBounds.update()`, `bounds` getter, `reset()`.
- Dependencies/integration: uses `TimeSpan.pad(...)` and bigint quantization helpers.
- Risks/study notes: the comment requires power-of-two `resolution`, but the class does not enforce that; update padding is one visible-duration on each side, so fetched span is 3x visible width.

## `sources/perfetto/ui/src/components/tracks/buffered_bounds_unittest.ts`
- Purpose: unit tests documenting the intended behavior of `BufferedBounds`.
- Important symbols: coverage for padding, quantization, no-op reuse, refetch on bound crossing, refetch on resolution change, reset semantics, and getter behavior.
- Dependencies/integration: uses `TimeSpan` and `BufferedBounds`.
- Risks/study notes: tests show the class is expected to handle negative times and large zoom-outs.

## `sources/perfetto/ui/src/components/tracks/counter_track.ts`
- Purpose: high-performance counter renderer with configurable y-modes (`value`/`delta`/`rate`), y-range policies, shared ranges, mipmap-backed SQL aggregation, buffered fetching, hover, and settings menus.
- Important symbols: `CounterTrack`, `CounterTrackAttrs`, setting descriptors, `useData()`, `createMipmapTable()`, `fetchCounterData()`, `counterValueExpression()`, `counterDisplayLabel()`, `counterDisplayUnit()`.
- Dependencies/integration: uses `__intrinsic_counter_mipmap`, `QuerySlot`/`SerialTaskQueue`, `BufferedBounds`, `RangeSharer`, chunked task yielding, `renderer.drawStepArea(...)`, and optional background-priority feature flag.
- Risks/study notes: hover change detection uses `JSON.stringify()` per mouse move; `RangeSharer` only widens cached ranges and never shrinks them during a trace lifetime; numeric query results are stored as JS numbers/`Float32Array`, so very large values lose precision. `createMaterialized()` materializes the SQL source up front for expensive queries.

## `sources/perfetto/ui/src/components/tracks/debug_slice_track_details_panel.ts`
- Purpose: details panel for rows shown in debug slice tracks, including raw projected columns and best-effort links back to canonical `thread_state` or `slice` rows.
- Important symbols: `RAW_PREFIX`, `DebugSliceTrackDetailsPanel`, `maybeLoadThreadState()`, `maybeLoadSlice()`, `renderDetailsSection()`, `renderArgsSection()`.
- Dependencies/integration: expects debug slice tables shaped by `debug_tracks.ts`, uses `getThreadState()`, `getSlice()`, `getArgs()`, `SqlRef`, `threadStateRef()`, and `sliceRef()`.
- Risks/study notes: projection detection is heuristic and can misidentify rows if ids/timestamps/track ids happen to line up; `load()` pulls `SELECT *` for the selected id and then scans `raw_`-prefixed columns.

## `sources/perfetto/ui/src/components/tracks/debug_tracks.ts`
- Purpose: creates temporary user-facing debug slice/counter tracks from arbitrary SQL, optionally pivoted by a selected column.
- Important symbols: `addDebugSliceTrack()`, `addDebugCounterTrack()`, `createTableForSliceTrack()`, `createTableForCounterTrack()`, `addPivotedSliceTracks()`, `addPivotedCounterTracks()`, `RAW_PREFIX`.
- Dependencies/integration: materializes SQL with `createPerfettoTable()`, registers `SliceTrack`/`CounterTrack`, pins `TrackNode`s into the current workspace, and uses `DebugSliceTrackDetailsPanel` plus `getColorForSlice()`.
- Risks/study notes: `trackCounter` is a process-global incrementer, not trace-scoped; auto-discovering `rawColumns` issues a `LIMIT 0` query over the source SQL; pivot mode creates one track per distinct pivot value and filters via SQL literal equality.

## `sources/perfetto/ui/src/components/tracks/feature_flags.ts`
- Purpose: defines the `trackBackgroundDataLoading` feature flag used by track data loaders.
- Important symbols: `CHUNKED_TASK_BACKGROUND_PRIORITY`.
- Dependencies/integration: plugs into `core/feature_flags` and is consumed by `counter_track.ts`.
- Risks/study notes: default is `false`, so background loading is opt-in.

## `sources/perfetto/ui/src/components/tracks/range_sharer.ts`
- Purpose: per-trace cache for sharing y-axis min/max ranges across related counter tracks.
- Important symbols: `RangeSharer.getRangeSharer()`, `share()`, `RangeSharingParams`, `traceToRangeSharer`.
- Dependencies/integration: keyed by `yRangeSharingKey` plus `yMode`, `yDisplay`, and `chartHeightSize`, and used by `CounterTrack`.
- Risks/study notes: shared ranges only expand over time and are never explicitly cleared except when the `Trace` is garbage-collected; `yDisplay` is typed as generic `string`, so compile-time strictness is looser than in `CounterTrack`.
