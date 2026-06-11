## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/widgets.ts`
- Purpose: shared Mithril UI primitives for Data Explorer query-builder screens: action buttons, list items, inline forms, warning modals, empty/error states, and a resizable SQL editor.
- Important symbols:
  `RoundActionButton`, `ResultsPanelEmptyState`, `ListItem`, `DraggableItem`, `IssueList`, `TableDescription`, `InlineEditList<T>`, `InlineField`, `showWarningModal`, `showStateOverwriteWarning`, `showExportWarning`, `ResizableSqlEditor`.
- Dependencies: heavily composes Perfetto widget layer (`Button`, `TextInput`, `PopupMultiSelect`, `Editor`, `ResizeHandle`, `Callout`, `Tooltip`, `modal`) plus Data Explorer types (`QueryNode`, `NodeModifySection`, `SqlTable`).
- Integration role: this is the reusable presentation toolkit for node modify panels and results UX; `createErrorSections()` bridges node runtime issues into UI sections.
- Risks:
  `InlineEditList` mutates the passed `items` array before cloning, so callers relying on strict immutability may observe transient mutation.
  `ListItem` keyboard activation always runs `actions?.[0]`, not `onclick`, which can diverge from mouse behavior.
  `ResizableSqlEditor` initializes DOM height to `400px` but internal `editorHeight` starts at `0` until resize starts; behavior depends on `onResizeStart` firing before `onResize`.
  Several callbacks use non-null assertions on DOM refs.
- Study notes: `OutlinedField` infers select-vs-input from whether children exist; `showWarningModal` resolves `false` on both cancel and close; `ResultsPanelEmptyState` is a custom wrapper distinct from generic `EmptyState`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_node.ts`
- Purpose: core type/model definition for Data Explorer graph nodes and graph queries.
- Important symbols:
  `nextNodeId()`, `ensureCounterAbove()`, `NodeType`, `singleNodeOperation()`, `NodeActions`, `NodeContext`, `SecondaryInputSpec`, `QueryNode`, `Query`.
- Dependencies: only type imports plus `protos.PerfettoSqlStructuredQuery`; this file is intentionally low-level and serialization-oriented.
- Integration role: defines the contract all Data Explorer nodes must implement, including runtime-only context injection and serializable `attrs`.
- Risks:
  `nodeCounter` is module-global state; ID generation order depends on process lifetime and reset behavior in tests.
  `ensureCounterAbove` only understands decimal numeric IDs; non-numeric/custom IDs are ignored.
  `singleNodeOperation` must stay manually synchronized with `NodeType`; missing enum additions would cause behavior drift.
- Study notes: `NodeContext` is explicitly non-serialized, while `attrs` must be JSON-safe; `secondaryInputs.connections` is a `Map<number, QueryNode>` with cardinality metadata rather than a sparse array.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_node_unittest.ts`
- Purpose: unit coverage for lightweight query-node helpers plus adjacent graph/query utilities.
- Important coverage:
  uniqueness and numeric-string shape of `nextNodeId`;
  truth table checks for `singleNodeOperation`;
  `queryToRun` and `isAQuery` behavior;
  `notifyNextNodes` propagation to `onPrevNodesUpdated`.
- Dependencies: Vitest/Jest-style assertions plus external helpers from `query_builder_utils` and `graph_utils`.
- Integration role: documents intended semantics around operation-change flags and downstream notifications more than deep node behavior.
- Risks/gaps:
  `ensureCounterAbove()` is untested here.
  The “setOperationChanged” block only mutates `context.hasOperationChanged` directly; it does not exercise any helper/API.
  Tests use heavily cast mock `QueryNode`s, so interface drift may not fail loudly.
- Study notes: comments clarify that downstream invalidation is expected elsewhere (`QueryExecutionService.invalidateNode`), not via `nextNodes` traversal here.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/recent_graphs.ts`
- Purpose: localStorage-backed persistence and sidebar UI for recent Data Explorer graphs, with a hidden “working slot” at index `0`.
- Important symbols:
  `RECENT_GRAPH_ENTRY_SCHEMA`, `RecentGraphsStorage`, singleton `recentGraphsStorage`, `RecentGraphCard`, `RecentGraphsSection`.
- Dependencies: Mithril, `zod` for storage validation, `serializeState`, `getAllNodes`, card/button widgets, semantic icons.
- Integration role: persists current graph state across sessions, manages transition from current work to historical entries, and renders load/star/rename/remove affordances.
- Risks:
  storage policy is index-sensitive: removing or editing index `0` can affect the hidden working slot if callers misuse indices.
  `generateName()` uses locale formatting and minute precision only; multiple finalizations within a minute may collide visually.
  Direct singleton state means tests and multiple consumers share mutable process-global storage.
  `saveCurrentState` ignores empty graphs, so clearing to empty does not overwrite a previously persisted graph.
- Study notes: starred graphs are exempt from `maxItems` trimming; UI intentionally skips index `0` and sorts starred before unstarred without reordering underlying storage.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/recent_graphs_unittest.ts`
- Purpose: verifies recent-graph storage semantics, especially working-slot behavior, localStorage persistence, starring, renaming, and trimming.
- Important coverage:
  `finalizeCurrentGraph()` no-op and rollover cases;
  `getCurrentJson()` skipping empty working slots;
  `setStarred`, `rename`, `getJson`, `remove`, `clear`, `generateName`;
  persistence side effects into `recentExploreGraphs`.
- Dependencies: real `window.localStorage`, singleton `recentGraphsStorage`, test helper `createEntry`.
- Integration role: acts as executable documentation for the hidden index-0 working slot and max-items policy.
- Risks/gaps:
  tests mutate singleton fields like `maxItems`; cleanup is manual per test.
  load-time schema validation and corrupted JSON handling are not directly tested.
  UI components (`RecentGraphCard`, `RecentGraphsSection`) are not covered.
- Study notes: tests treat index `0` as ordinary data in some cases; consumers need to remember that UI semantics skip it even though storage methods do not.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/selection_utils.ts`
- Purpose: helper to map a multi-selection set to the primary node whose details panel should be shown.
- Important symbol: `getPrimarySelectedNode(selectedNodeIds, rootNodes)`.
- Dependencies: `QueryNode` and `getAllNodes`.
- Integration role: bridges selection state (`Set<string>`) to concrete graph nodes for detail rendering.
- Risks:
  behavior depends on JS `Set` insertion order; “primary” is not spatial or deterministic beyond insertion history.
  Performs a full `getAllNodes` walk and linear `find` each call.
- Study notes: returns `undefined` when selection is empty or stale IDs no longer exist in the graph.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/styles.scss`
- Purpose: aggregate and define Data Explorer styling for layout, documentation rendering, charts, group nodes, and embedded graph previews.
- Important configuration:
  imports `builder.scss`, `results_panel.scss`, `dashboard.scss`;
  top-level namespace `.pf-data-explorer`;
  chart/grid/card class families;
  group-node visuals under `.pf-node.pf-node--group`.
- Dependencies: assumes Perfetto CSS variables and widget class names (`pf-tabs__content`, `pf-resize-handle`, `pf-form`, `pf-node-header`, etc.).
- Integration role: establishes the plugin’s layout contract and several component-specific overrides that code in `widgets.ts` and dashboard/chart views rely on.
- Risks:
  many selectors couple tightly to third-party/internal widget DOM structure.
  `:has(.pf-node--group)` may have browser support/perf implications depending on target environment.
  large stylesheet centralizes many concerns, so refactors in one UI area may cause unrelated regressions.
- Study notes: comments are high-signal here, especially around tab-content sizing, chart width specificity, and why flex lines must not stretch.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/tab_io_unittest.ts`
- Purpose: unit coverage for tab export/import shape validation and dashboard serialization/hydration robustness.
- Important coverage:
  `isSerializedTabExport`;
  `deserializeDashboardsFromExport` against malformed arrays, invalid items, and brush-filter edge cases;
  `serializeDashboardsForTab`, including BigInt-to-number conversion and omission of `graphTabId`;
  round-trip integrity through `JSON.stringify/parse`.
- Dependencies: types from `data_explorer`, `graph_io`, and `data_explorer_tabs_storage`.
- Integration role: guards import/export compatibility for Data Explorer tabs with embedded dashboards.
- Risks/gaps:
  tests validate permissive parsing behavior, but not version migration behavior beyond the visible schema.
  BigInt conversion is only tested for small values; overflow/precision behavior is not explored.
- Study notes: the malformed `dashboards` tests show this code intentionally treats imported JSON as hostile and drops invalid fragments rather than failing whole import.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DebugTracks/index.ts`
- Purpose: plugin registering commands that turn ad-hoc SQL into debug slice/counter tracks, optionally pivoted by a column.
- Important symbols:
  plugin id `dev.perfetto.DebugTracks`;
  commands `AddDebugSliceTrack`, `AddDebugCounterTrack`, and `WithPivot` variants;
  helpers `getStringFromArgOrPrompt`, `getStringFromArgOrDefault`.
- Dependencies: `addDebugCounterTrack`, `addDebugSliceTrack`, command registry, omnibox prompting, `exists()`.
- Integration role: command-driven diagnostics/debugging hook rather than automatic trace-derived tracks.
- Risks:
  arbitrary SQL is accepted from args/prompt and sent to downstream track builders.
  prompt-cancel behavior is implicit via `undefined` return from omnibox; comments mention exceptions but function body just awaits prompt.
- Study notes: `titleArg` is optional and defaults are hardcoded per track type; pivot commands require both query and pivot column.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DeeplinkQuerystring/index.ts`
- Purpose: consumes initial route query-string arguments after trace load to select an event, zoom a visual span, and/or open a query tab.
- Important symbols:
  module-global `routeArgsForFirstTrace`;
  plugin dependency on `QueryPagePlugin`;
  `zoomPendingDeeplink`, `selectInitialRouteArgs`.
- Dependencies: route/app types, timeline/time helpers, query-result parser `NUM`, trace selection APIs.
- Integration role: one-shot handoff from app routing into post-load trace UI behavior.
- Risks:
  `table`, `ts`, and `dur` are interpolated directly into SQL from route args; this assumes trusted or sanitized inputs upstream.
  route args are consumed only for the first trace via module-global state.
  selection lookup depends on target tables having `id`, `ts`, and optionally `dur`.
- Study notes: zoom only applies if the requested span is ordered and within trace bounds; query deep link opens a results tab titled `Deeplink Query`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.EntityStateResidency/entity_state_residency_selection_aggregator.ts`
- Purpose: area-selection aggregator for counter tracks tagged as entity-state residency, materializing a summary table over the selected window.
- Important symbols:
  aggregator id `entity_state_residency_aggregation`;
  `probe(area)` filtering by `COUNTER_TRACK_KIND` and `tags.type === 'entity_state'`;
  `getColumnDefinitions()` and `getTabName()`.
- Dependencies: aggregation interfaces, `Duration.toSeconds`, TP module `android.entity_state_residency`.
- Integration role: backs a custom area-selection tab showing time-in-state metrics for matching tracks.
- Risks:
  SQL interpolates `trackIds`, `area.start`, and `area.end` directly.
  `rate_percent` divides by `durationSec`; zero-length selections would be problematic.
  output groups by `track_id, entity_name, state_name` in the CTE then again in outer query, which is slightly redundant.
- Study notes: uses `value_at_max_ts` on negated timestamp to recover first sample in-range and computes delta from first/last residency counters.

## `sources/perfetto/ui/src/plugins/dev.perfetto.EntityStateResidency/index.ts`
- Purpose: plugin that registers entity-state residency aggregation and creates counter tracks grouped under `POWER -> Entity Residency`.
- Important symbols:
  plugin dependency on `StandardGroupsPlugin`;
  `createAggregationTab(..., new EntityStateResidencySelectionAggregator(), 200)`;
  per-state counter track creation via `CounterTrack.createMaterialized`.
- Dependencies: TP module `android.entity_state_residency`, workspace `TrackNode`, track tags including `type: 'entity_state'`.
- Integration role: turns module-backed residency data into visible tracks and equips those tracks with the area aggregation above.
- Risks:
  URI construction uses raw entity/state names, which may contain characters awkward for URIs or dedupe expectations.
  all tracks for an entity share `yRangeSharingKey`, so bad grouping could distort scaling.
- Study notes: creates one summary group per entity and one leaf counter track per `(entity_name, state_name, track_id)`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.FirefoxProfilerMarkers/index.ts`
- Purpose: lays out imported Firefox profiler marker tracks under thread groups, optionally nested by marker category.
- Important symbols:
  `collectMarkerRows()`, `getOrCreateCategoryGroup()`;
  plugin dependency on `ProcessThreadGroupsPlugin`;
  track type filter `firefox_marker`.
- Dependencies: `SliceTrack.create`, `SourceDataset`, `ThreadSliceDetailsPanel`, workspace groups, query arg extraction from `track.dimension_arg_set_id`.
- Integration role: converts low-level imported Gecko marker tracks into a Firefox-Profiler-like thread/category hierarchy in the workspace.
- Risks:
  grouping relies on extracted dimension args being present and typed as expected.
  module-local `categoryGroups` cache keys by `utid:category`; reused only during one trace load.
- Study notes: category wrapper is skipped for threads with only one category to reduce UI noise; each logical marker track becomes a filtered `slice` dataset by `track_id`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Frames/actual_frames_track.ts`
- Purpose: builds the “actual frames” slice track with jank-based colorization.
- Important symbols:
  many precomputed `ColorScheme`s;
  `createActualFramesTrack(...)`;
  internal `getColorSchemeForJank(jankTag, jankSeverityType)`.
- Dependencies: `SliceTrack`, `SourceDataset` rooted at `actual_frame_timeline_slice`, `ThreadSliceDetailsPanel`.
- Integration role: renderer factory used by the Frames plugin for both standard and experimental jank classification tracks.
- Risks:
  unrecognized jank tags map to pink fallback, which may hide taxonomy drift.
  classification choice is controlled by `useExperimentalJankForClassification`, switching between `jank_tag` and `jank_tag_experimental`.
- Study notes: partial-jank and full-jank paths use different palettes; `Non-perceivable Jank` is always near-white.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Frames/expected_frames_track.ts`
- Purpose: builds the “expected frames” slice track with a single green color scheme.
- Important symbols: `createExpectedFramesTrack(...)`, constant `GREEN`.
- Dependencies: `SliceTrack`, `SourceDataset` from `expected_frame_timeline_slice`, `ThreadSliceDetailsPanel`.
- Integration role: paired with actual-frames tracks to visualize expected frame timelines per process.
- Risks: minimal logic; correctness mostly depends on upstream track grouping and schema alignment.
- Study notes: unlike actual frames, no custom classification or extra columns beyond standard slice basics.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Frames/frame_selection_aggregator.ts`
- Purpose: area-selection aggregator for actual-frame slice tracks, summarizing jank types and durations.
- Important symbols:
  exported track kind `ACTUAL_FRAMES_SLICE_TRACK_KIND`;
  `FrameSelectionAggregator` with `probe`, `getTabName`, `getColumnDefinitions`.
- Dependencies: aggregation adapter helpers `selectTracksAndGetDataset`, `createIITable`, query-result schema constants.
- Integration role: enables a `Frames` aggregation tab over selected actual-frame tracks.
- Risks:
  only tracks tagged with the custom kind participate; experimental actual-frames track omits that kind in `Frames/index.ts`.
  materialized table name is fixed (`frame_aggregation`), so concurrent/overlapping use assumes engine/session isolation.
- Study notes: aggregation uses `createIITable` to window the dataset to the selected interval before summarizing `jank_type` and `dur`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Frames/index.ts`
- Purpose: main Frames plugin that discovers expected/actual Android frame timeline tracks, registers them, and adds area aggregation.
- Important symbols:
  plugin id `dev.perfetto.Frames`;
  setting `showExperimentalJankClassification`;
  helpers `addExpectedFrames`, `addActualFrames`, `makeUri`.
- Dependencies: `ProcessThreadGroupsPlugin`, zod-backed settings registration, `createExpectedFramesTrack`, `createActualFramesTrack`, `FrameSelectionAggregator`.
- Integration role: process-scoped track discovery and workspace placement for frame-timeline data.
- Risks:
  experimental track is reload-gated via setting and is intentionally not tagged with `ACTUAL_FRAMES_SLICE_TRACK_KIND`, so it will not feed the frames aggregation.
  `trackIds` are derived from comma-separated SQL `group_concat`; correctness depends on stable formatting.
- Study notes: both queries compute `maxDepth` with `__max_layout_depth`; actual-frame standard track gets both `SLICE_TRACK_KIND` and custom aggregation kind tags.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/common.ts`
- Purpose: shared Ftrace plugin types for persisted filter state and event-count metadata.
- Important symbols: `FtraceFilter`, `FtracePluginState`, `FtraceStat`.
- Dependencies: none.
- Integration role: schema contract between the Ftrace plugin store, explorer UI, and track filtering.
- Risks: comments indicate exclude-list semantics are intentional; consumers must invert checked-state correctly.
- Study notes: `cpuFilter` is also exclusion-based, not inclusion-based.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_details_panel.ts`
- Purpose: details panel for a single ftrace event, including parsed arguments.
- Important symbols:
  class `FtraceEventDetailsPanel`;
  `load()`/`loadArgs()`;
  render uses `DetailsShell`, `GridLayout`, `Tree`, and `Timestamp`.
- Dependencies: trace engine query against `ftrace_event`, argument helpers `parseArgs`/`renderArguments`, `__intrinsic_arg_set_to_json`.
- Integration role: attached by `createFtraceTrack` to timeline event selection.
- Risks:
  SQL interpolates `row.id` directly.
  arguments load lazily and panel state is instance-local; repeated openings re-query.
- Study notes: details view is split into “Details” and “Arguments”; it only parses args when `arg_set_id` is non-null.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_explorer.scss`
- Purpose: small stylesheet for the tabular Ftrace explorer view.
- Important configuration: monospace font, compact font size, inline color square beside event names.
- Dependencies: class names emitted by `ftrace_explorer.ts`.
- Integration role: visual polish for the Ftrace events tab rather than timeline tracks.
- Risks: minimal; mostly structural nesting assumptions.
- Study notes: `.pf-ftrace-colorbox` mirrors the per-name material color shown in the grid.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_explorer.ts`
- Purpose: Mithril tab view for browsing, filtering, paginating, hovering, and exporting raw ftrace events.
- Important symbols:
  `FtraceExplorer`, `FtraceExplorerCache`, `getFtraceCounters`, `fetchFtraceEventCount`, `queryFtraceEvents`, export helpers.
- Dependencies: `SerialTaskQueue`/`QuerySlot` for declarative async fetching, `Grid`, `PopupMultiSelect`, `DataGridExportButton`, timeline hover APIs, SQL helpers.
- Integration role: the heavyweight inspection UI paired with the per-CPU ftrace tracks.
- Risks:
  SQL strings inline quoted event names via `'${s}'`; unusual event names could break query syntax if not sanitized upstream.
  `NOT IN ()` with empty lists depends on SQLite/TP tolerance.
  counter discovery query is called out as very slow on large traces.
  hover handling assumes virtualization offset math stays aligned with returned page.
- Study notes: CPU/event filters are exclusion-based in storage but shown as checked=included in the UI; export re-fetches all visible-window events, not just the current page.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_track.ts`
- Purpose: creates a per-CPU ftrace timeline track whose dataset reacts to filter-store changes.
- Important symbols: `createFtraceTrack`, `FTRACE_INSTANT_WIDTH_PX`.
- Dependencies: `SliceTrack`, dynamic `SourceDataset`, `materialColorScheme`, `FtraceEventDetailsPanel`.
- Integration role: leaf track renderer used by the Ftrace plugin for each discovered CPU.
- Risks:
  SQL source is rebuilt with interpolated excluded names on every render cycle if filter state changes.
  comment notes dataset function is polled every render, so expensive string rebuilds are on the hot path.
- Study notes: root table is `ftrace_event`; the track uses custom instant rendering width and tooltips by event name.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/index.ts`
- Purpose: main Ftrace plugin wiring together persisted filter state, per-CPU tracks, the Ftrace explorer tab, and a command to show that tab.
- Important symbols:
  `VERSION = 1`, `DEFAULT_STATE`;
  store key `dev.perfetto.FtraceFilters`;
  tab URI `perfetto.FtraceRaw#FtraceEventsTab`;
  helper `getFtraceCpus`.
- Dependencies: Mithril, `TrackNode`, `Cpu`, `createFtraceTrack`, `FtraceExplorer`.
- Integration role: owns plugin state lifecycle and exposes both workspace tracks and a tabbed raw-event explorer.
- Risks:
  state migration only checks a `version` field and otherwise resets to defaults.
  `onExpand` auto-opens the tab once, coupling workspace interaction to tab behavior.
- Study notes: the CPU list comes from `ftrace_event JOIN cpu USING (ucpu)`; the tab cache stores counters and CPUs separately from persisted filter state.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/styles.scss`
- Purpose: stylesheet entrypoint for the Ftrace plugin.
- Important configuration: only `@import "ftrace_explorer";`.
- Dependencies: Sass import resolution and `ftrace_explorer.scss`.
- Integration role: ensures explorer styles are bundled when the plugin imports `./styles.scss`.
- Risks: minimal; pure aggregation file.
- Study notes: no standalone selectors live here.

## `sources/perfetto/ui/src/plugins/dev.perfetto.Gpu/index.ts`
- Purpose: GPU plugin that discovers GPU frequency, counter, and slice tracks, groups them under the standard GPU workspace section, and handles multi-GPU/multi-machine naming and ordering.
- Important symbols:
  `GpuFreqTrack`, `GPU_COUNTER_SCHEMAS`, `GPU_SLICE_SCHEMAS`, `SUMMARY_GROUP_SORT_BASE`;
  methods `addGpuFreq`, `addCounters`, `addSlices`, `getGroupByName`, `addToGpuGroup`.
- Dependencies: `Gpu` helper, `StandardGroupsPlugin`, `TraceProcessorTrackPlugin`, TP counter/slice track renderers, `createPerfettoTable`.
- Integration role: central organizer for trace-processor GPU-derived tracks with nuanced grouping and sort-order policy.
- Risks:
  many URI/group keys are synthesized from names; collisions or awkward characters are possible.
  grouping logic is schema-driven and manual, so new TP track types require code updates in schema arrays.
  custom counter group behavior only applies to schema type `gpu_counter`.
- Study notes: comments clearly document ordering invariants; frequency tracks are special-cased to convert kHz to Hz; slice discovery precomputes `__gpu_tracks_to_create` for grouped layout.

## `sources/perfetto/ui/src/plugins/dev.perfetto.GpuByProcess/index.ts`
- Purpose: per-process GPU view that groups `gpu_slice` activity under process nodes, with CUDA/HIP-specific device/context/stream hierarchies and a fallback per-hardware-queue layout.
- Important symbols:
  `discoverCudaHipTracks`, `discoverFallbackTracks`, `discoverApiTracks`, `LeafTrack`, `PathPart`.
- Dependencies: `SliceTrack`, `SourceDataset`, `Gpu`, `ProcessThreadGroupsPlugin`, `ThreadSliceDetailsPanel`.
- Integration role: complements the global GPU plugin by projecting GPU work into process-centric workspace organization.
- Risks:
  API-specific discovery is currently only CUDA/HIP; fallback must stay in sync with any future API discoverers or it will double-classify slices.
  several SQL predicates use `extract_arg(...)` in subqueries and raw interpolation.
  generated URIs/path keys depend on numeric identifiers staying process-scoped as comments describe.
- Study notes: explicit `ORDER BY ts` in custom subqueries is important because SliceTrack’s mipmap operator assumes sorted timestamps; hierarchy collapses device/context levels when only one distinct value exists.

## `sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/common.ts`
- Purpose: heap-profile type classification helpers shared by the heap-profile plugin and details panels.
- Important symbols: `ProfileType`, `ProfileDescriptor`, `isProfileDescriptor`, `profileDescriptor`.
- Dependencies: none.
- Integration role: translates track/event `type` strings like `java_heap_graph` or `heap_profile:libc.malloc` into stable enum/category metadata.
- Risks:
  `profileDescriptor` throws on unknown types, so callers must gate with `isProfileDescriptor` or trust upstream data.
  string splitting for generic heap profiles only keeps the first suffix after `:`.
- Study notes: Java heap graphs have no `heapName`; native/java sampled profiles get special labels while other `heap_profile:*` types fall into a generic renderer.

## `sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/heap_profile_details_panel.ts`
- Purpose: flamegraph-based details panel for heap-profile events and area selections, including heap-dump explorer actions and pprof download for supported profile types.
- Important symbols:
  `HeapProfileFlamegraphDetailsPanel`;
  `flamegraphMetrics`, `flamegraphMetricsForHeapProfile`;
  `downloadPprof`;
  optional-action builders for heap-graph views.
- Dependencies: large stack of flamegraph/query-flamegraph widgets, extensions API, trace converter, modal UI, TP SQL modules for heap-profile and heap-graph trees.
- Integration role: the main analysis surface for heap profile tracks and selections, parameterized by `ProfileDescriptor`.
- Risks:
  SQL is heavily string-interpolated with `upid`, `ts`, `tsEnd`, `heapName`.
  serialization migration is transitional and explicitly slated for later removal.
  Java heap-graph optional actions depend on another plugin (`com.android.HeapDumpExplorer`) being enabled.
- Study notes: native/generic/java-sample profiles use callstack aggregation over `heap_profile_allocation`; Java heap graphs expose four metrics (object/dominated size/count) and can materialize duplicate-object views for SQL-table tabs.

## `sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/heap_profile_track.ts`
- Purpose: track factory for heap-profile timeline slices that open the flamegraph details panel.
- Important symbols: `createHeapProfileTrack(...)`.
- Dependencies: `SliceTrack`, `SourceDataset`, `profileDescriptor`, `HeapProfileFlamegraphDetailsPanel`, `FlamegraphState`.
- Integration role: renderer used by `HeapProfile/index.ts` for each `(upid, profile type)` track.
- Risks:
  colorizer hashes on `slice.ts.toString()`, so colors are time-derived rather than type-derived.
  state is externally managed and passed back through callbacks; wrong sharing could couple unrelated panels.
- Study notes: dataset is filtered by `upid` over a per-type table/view; details panel computes `tsEnd` as `row.ts + row.dur`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/index.ts`
- Purpose: main heap-profile plugin that materializes a unified event table, discovers heap profile types, creates per-process tracks, auto-selects a default profile, and registers area-selection flamegraph tabs.
- Important symbols:
  `EVENT_TABLE_NAME = 'heap_profile_events'`;
  plugin state schema keyed by `ProfileType`;
  `createHeapProfileTable`, `getHeapTypes`, `addProcessTracks`, `selectHeapProfile`, `traceHasTimelineData`.
- Dependencies: `ProcessThreadGroupsPlugin`, SQL view/table helpers, flamegraph state schema, feature flag registration, selection APIs, `HeapProfileFlamegraphDetailsPanel`.
- Integration role: orchestrator for all heap-profile timeline and flamegraph behavior.
- Risks:
  state schema uses `z.record(z.enum(ProfileType), ...)`; this depends on runtime enum behavior and migration defaults.
  created per-type views are indexed only by incrementing `typeIdx`, not type name.
  default selection behavior branches on a feature flag and presence/absence of timeline data, which may surprise callers.
- Study notes: unified table merges zero-duration Java heap-graph snapshots with duration-based heap-profile slices; non-graph profiles register area-selection tabs, while Java heap graphs are track-event selections.

## `sources/perfetto/ui/src/plugins/dev.perfetto.InsightsPage/index.ts`
- Purpose: registers an `/insights` page and sidebar menu entry.
- Important symbols: plugin id `dev.perfetto.InsightsPage`, page route `/insights`.
- Dependencies: Mithril, `InsightsPage`, page/sidebar registration APIs.
- Integration role: routing shell only.
- Risks: page is effectively empty unless `InsightsPage` is expanded elsewhere.
- Study notes: sidebar section is `current_trace` with icon `insights`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.InsightsPage/insights_page.ts`
- Purpose: placeholder Mithril component for the insights page.
- Important symbol: `InsightsPage.view()` returning `m('.insights-page')`.
- Dependencies: Mithril only.
- Integration role: current route target for the plugin above, but contains no content.
- Risks: empty page may be confusing unless intentionally reserved.
- Study notes: this is scaffolding, not substantive feature code yet.

## `sources/perfetto/ui/src/plugins/dev.perfetto.InstrumentsSamplesProfile/index.ts`
- Purpose: plugin for Apple Instruments samples, creating per-process and per-thread profiling tracks plus an area-selection flamegraph tab.
- Important symbols:
  `INSTRUMENTS_SAMPLES_PROFILE_TRACK_KIND`;
  plugin state schema for flamegraph state;
  `createProcessInstrumentsSamplesProfileTrack`, `createThreadInstrumentsSamplesProfileTrack`, `selectInstrumentsSample`.
- Dependencies: `ProcessThreadGroupsPlugin`, `CpuProfilePlugin`’s `createProfilingTrack`, `metricsFromTableOrSubquery`, `FlamegraphPanel`, `SourceDataset`.
- Integration role: imports Instruments callsite samples into the same profiling/flamegraph UX model used elsewhere in Perfetto.
- Risks:
  area-selection query interpolates selection bounds and track IDs directly.
  both process and thread tracks share one plugin-level details-panel flamegraph state, so panel state is global across tracks.
  `selectInstrumentsSample` auto-selects the latest process profile on trace ready.
- Study notes: process tracks query `instruments_sample JOIN thread` to filter by `upid`; thread tracks filter directly by `utid`; area selection merges both process-level and thread-level selected tracks into one flamegraph.

## `sources/perfetto/ui/src/plugins/dev.perfetto.KernelTrackEvent/index.ts`
- Purpose: discovers “kernel_trackevent_*” trace-processor tracks and places them under process/thread/CPU/kernel workspace groups as counter or slice tracks.
- Important symbols:
  plugin id `dev.perfetto.KernelTrackEvent`;
  `addTracks`, `getTrackName`, `getOrCreateParentTrackNode`;
  summary node `Kernel track events` for custom-scoped tracks.
- Dependencies: `ProcessThreadGroupsPlugin`, `StandardGroupsPlugin`, `TraceProcessorTrackPlugin`, TP counter/slice track factories.
- Integration role: generic renderer for convention-based kernel trackevent tables emitted from ftrace-derived data.
- Risks:
  track classification is encoded by explicit `track.type` string list and `isCounter` check; new types must be added manually.
  `getTrackName` appends pid/tid/cpu/scope to names, which can create duplicated or awkward labels if source names already include them.
- Study notes: exactly one scope dimension is expected per row (`utid`, `upid`, `cpu`, or custom `scope`); process/thread tracks get sort order `20`, others `0`.
