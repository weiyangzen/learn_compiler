## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/treetable_demo.ts`
- Purpose: demo page for the `TreeTable` widget using a small in-memory file hierarchy.
- Important symbols: local `File` interface, nested `files` sample data, `renderTreeTable()`, and `TreeTableAttrs<File>` with `rows`, `getChildren`, and three columns.
- Dependencies/integration: Mithril rendering, `TreeTable` from `components/widgets/treetable`, and `renderWidgetShowcase()` to embed the demo inside the widgets showcase plugin.
- Risks/study notes: purely static demo data; good reference for generic typing and hierarchical row wiring. It exercises recursive children but not sorting, selection, or large-data behavior.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/virtual_canvas_demo.ts`
- Purpose: demonstrates `VirtualOverlayCanvas` as a scrollable container with canvas-based rendering over a very tall virtual area.
- Important symbols: `renderVirtualCanvas()`, fixed `width`, `rowCount = 65536`, `rowHeight = 20`, `onCanvasRedraw({ctx, canvasRect})`, and the spacer child sized to total content height.
- Dependencies/integration: uses Mithril, `VirtualOverlayCanvas`, and the common showcase wrapper.
- Risks/study notes: redraw loops over all `rowCount` rows and only culls with `canvasRect.overlaps(rect)`, so the demo itself is O(total rows) per redraw despite the virtualized display concept. Good example of overlay API shape, less good as a scalable drawing pattern.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/index.ts`
- Purpose: plugin entrypoint registering the widgets showcase page and sidebar link.
- Important symbols: default exported `PerfettoPlugin`, static `id = 'dev.perfetto.WidgetsPage'`, `onActivate(app)`, route `/widgets`, sidebar item in `settings`.
- Dependencies/integration: imports plugin stylesheet, Mithril, `App`, `PerfettoPlugin`, and `WidgetsPage`; integrates with `app.pages` and `app.sidebar`.
- Risks/study notes: activation is page-registration only; no trace-time state. Route-to-component handoff is a simple `render: (subpage) => m(WidgetsPage, {app, subpage})`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/sample_data.ts`
- Purpose: exports a large static `languages` array for demos/tests in the widgets page area.
- Important symbols: records have `id`, `lang`, `year`, `creator`, `typing`, `execution`.
- Dependencies/integration: no imports; pure data module.
- Risks/study notes: no declared type, so consumers infer a wide object-array type. Good seed data for grids/selects/search demos; correctness of historical language metadata is not validated here.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/styles.scss`
- Purpose: styles the widgets showcase page layout, menu, options panel, and widget preview container.
- Important symbols/config: BEM-style `.pf-widgets-page` block with `__showcase`, `__options`, `__widget-container`, `__menu`, `__content`; uses Perfetto CSS variables and helper functions like `color_hover()` / `color_active()`.
- Dependencies/integration: loaded by the plugin entrypoint; assumes global theme variables/functions exist in the SCSS pipeline.
- Risks/study notes: layout fixes menu width and widget max height; demo content larger than `500px` will clip/scroll inside container. `overflow: hidden` is repeated in `__options`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/widgets_page.ts`
- Purpose: main showcase page component with left-nav section list and per-widget content area.
- Important symbols: `WidgetSection` interface, large `WIDGET_SECTIONS` registry, `WidgetsPageAttrs`, `WidgetsPage.view()`, `currentSection` resolved from `subpage`.
- Dependencies/integration: imports many demo renderers plus `classNames`, `App`, and Mithril; route hash changes drive section switching.
- Risks/study notes: menu navigation mutates `window.location.hash` directly instead of using a router abstraction. `WidgetSection.view` is typed as `(app: App) => m.Children`, but many imported functions ignore the argument; this works by TS function compatibility but is loose API design.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/widgets_page_utils.ts`
- Purpose: reusable showcase scaffolding for widget demos plus small documentation helper.
- Important symbols: `Options`, `EnumOption`, `TransformOptions<T>`, `WidgetShowcase<T>`, `renderWidgetShowcase()`, `renderDocSection()`.
- Dependencies/integration: uses Perfetto form widgets (`Select`, `TextInput`, `Form`, `FormLabel`, `Switch`) and shared page CSS classes.
- Risks/study notes: state is stored in untyped `Record<string, unknown>` and cast back to `TransformOptions<T>`. Number input parsing uses `Number.parseInt`, so empty/invalid input becomes `NaN`; string/number controls return vnode arrays, relying on `Form` to accept flat child arrays.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/critical_user_interaction_track.ts`
- Purpose: builds a slice track over the `chrome_interactions` table with type-specific details panels.
- Important symbols: `createCriticalUserInteractionTrack(trace, uri)`, `SourceDataset` schema (`id`, `ts`, `dur`, `name`, `scopedId`, `type`), SQL `hash(type, scoped_id) AS id`, `detailsPanel` switch on `row.type`.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, Chrome CUI details panels, and trace-processor SQL tables.
- Risks/study notes: synthetic `id` is required because `scoped_id` is not unique; any hash collision would misidentify slices, though likely rare. Fallback uses generic table-backed details.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/generic_slice_details_tab.ts`
- Purpose: generic details panel that fetches one row from an arbitrary SQL table and renders its columns as a tree.
- Important symbols: `ColumnConfig`, `Columns`, `GenericSliceDetailsTab`, `load()`, `render()`, optional `columns` mapping for display-name overrides.
- Dependencies/integration: uses `Trace.engine.query`, `sqlValueToReadableString`, `DetailsShell`, `GridLayout`, `Tree`, `SqlRef`.
- Risks/study notes: SQL is assembled via string interpolation of `sqlTableName` and `id`; safe only if those values are internal/trusted. It renders all returned fields verbatim when no column config is provided, so schema drift directly changes UI.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/index.ts`
- Purpose: plugin entrypoint for Chrome critical user interaction tracks.
- Important symbols: static `id = 'org.chromium.CriticalUserInteraction'`, `onTraceLoad()`, `include perfetto module chrome.interactions`, command `AddInteractionTrack`, track URI `/critical_user_interactions`.
- Dependencies/integration: registers a command, a `TrackNode`, and a track renderer from `createCriticalUserInteractionTrack`.
- Risks/study notes: track is added on demand rather than automatically. Plugin ID string omits `Chrome` while directory name includes it; worth remembering when tracing command/registry references.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/page_load_details_panel.ts`
- Purpose: specialized details panel for `chrome_page_loads`.
- Important symbols: `PageLoadDetailsPanel`, `Details` schema with named fields such as `Navigation start`, `FCP`, `LCP`, `DOMContentLoaded`, `performance.mark timings`, `Navigation ID`, `Browser process`, `URL`.
- Dependencies/integration: relies on the reusable SQL-backed `Details` widget and Perfetto time/process/url field helpers.
- Risks/study notes: strong example of declarative details schemas. Null-sensitive fields use `skipIfNull`/`skipIfEmpty` rather than custom render logic.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/startup_details_panel.ts`
- Purpose: manual details panel for `chrome_startups`.
- Important symbols: local `Data` interface, `load()` query against `chrome_startups`, `Time.fromRaw`, `asUpid`, `DurationWidget`, `Timestamp`, `SqlRef`.
- Dependencies/integration: uses direct SQL, type parsers (`LONG`, `NUM`, `STR`, `STR_NULL`), and common details/tree widgets.
- Risks/study notes: query aliases `durTofirstVisibleContent` and TS field `durToFirstVisibleContent` differ only by casing; code handles this explicitly. Missing `launchCause` is optional and omitted from UI.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/web_content_interaction_details_panel.ts`
- Purpose: details panel for `chrome_web_content_interactions`.
- Important symbols: `WebContentInteractionPanel`, query selecting `ts`, `dur`, `interaction_type`, `renderer_upid`, and standard tree-based render.
- Dependencies/integration: same trace/query/widget stack as other Chrome interaction panels.
- Risks/study notes: visible bug: `this.data.dur` is assigned `iter.ts` instead of `iter.dur`, so displayed duration will be wrong. File also contains a duplicated copyright/license header.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeNavigation/index.ts`
- Purpose: utility plugin for Chromium navigation traces, providing commands to pin relevant tracks and build a focused workspace.
- Important symbols/config: regex arrays `PIN_TRACK_NAME_PATTERNS` and `INTERESTING_TRACKS_NAME_PATTERNS`, workspace name `Chrome Navigations`, commands `org.chromium.PinNavigationTracks` and `org.chromium.CreateWorkspaceWithTracks`.
- Dependencies/integration: uses `Trace.commands`, `TrackNode.clone()`, `currentWorkspace.flatTracks`, and workspace APIs.
- Risks/study notes: regexes are broad (`WebContentsImpl*`, `Navigation.*`) and may overmatch. Workspace creation preserves ancestors via recursive `visit()`, which is the key behavior to study.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_details_panel.ts`
- Purpose: large, feature-rich details panel for EventLatency slices, combining raw slice details, jank diagnosis, cross-track references, and stage-breakdown comparisons.
- Important symbols: helper functions `getPath`, `findSliceInTreeByPath`, `durationDelta`; class state for `sliceDetails`, `jankySlice`, `references`, `relevantThreadStage`, `eventLatencyBreakdown`, `prev/next` breakdowns; multiple `load*()` phases.
- Dependencies/integration: tightly integrated with Chrome scroll-jank stdlib tables, `EVENT_LATENCY_TRACK`, `SCROLL_TIMELINE_TRACK`, `SCROLL_TIMELINE_V4_TRACK`, descendant-slice helpers, and `ScrollJankCauseMap`.
- Risks/study notes: complexity is in cross-linking plugin-generated slices back to raw/stdlib data. Notable risk: "next EventLatency" query orders `id > ... ORDER BY id DESC LIMIT 1`, which returns the farthest later event, not the nearest next one.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_model.ts`
- Purpose: materializes a synthetic table backing the EventLatency visualization track.
- Important symbols/config: `JANKY_LATENCY_NAME`, `EVENT_LATENCY_TABLE_DEFINITION`, `createEventLatencyModel(engine)`, CTEs `event_latencies`, `latency_stages`, `event_latency_height_per_row`, `event_latency_layout_offset`.
- Dependencies/integration: depends on Perfetto SQL modules `chrome.event_latency` and `chrome.scroll_jank.scroll_jank_intervals`, `generateSqlWithInternalLayout`, and `EVENT_LATENCY_TRACK.tableName`.
- Risks/study notes: this model merges parent EventLatency slices with descendant stage slices and computes flattened depth offsets per top-level event row. Good file to study how plugin tracks build stable SQL schemas and custom layout tables.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_track.ts`
- Purpose: track renderer over the EventLatency model table.
- Important symbols: `createEventLatencyTrack(trace)`, `rootTableName`, dataset schema (`id`, `ts`, `dur`, `name`, `depth`), color override for `JANKY_LATENCY_NAME`.
- Dependencies/integration: ties `EVENT_LATENCY_TRACK.tableName` to `SliceTrack`, `SourceDataset`, `EventLatencySliceDetailsPanel`, and shared slice colorizer.
- Risks/study notes: straightforward adapter layer; model correctness is far more important than renderer logic here.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/flat_colored_duration_track.ts`
- Purpose: generic helper to visualize intervals as flat slices colored by duration magnitude.
- Important symbols: `createFlatColoredDurationTrack(trace, uri, sqlSrc)`, log2-based color normalization over approximately 4–32 ms, inline anonymous details panel.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, color utilities, and common tree/timestamp/duration widgets.
- Risks/study notes: input SQL must return `id`, `ts`, `dur`; negative/null durations are not explicitly guarded before `Math.log2`, only clamped after `Math.max(..., 1)`. Reused for VSync/input delta tracks in the main plugin.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/frame_timeline_model.ts`
- Purpose: constructs a synthetic frame-timeline table from `Extend_VSync` slices and their Android choreographer arguments.
- Important symbols: `FrameTimelineSliceClassification` enum, `createFrameTimelineModel()`, `CreateFrameTimelineModelArgs`, `FrameTimelineModel`, large SQL with `extend_vsync_slices`, `frame_timelines`, descendant/header layout, and final `hasFrameTimelines` probe.
- Dependencies/integration: relies on `generateSqlWithInternalLayout`, `tryQuery`, extracted slice args, and downstream `frame_timeline_track`.
- Risks/study notes: heavy SQL transformation with multiple fallback paths, including traces that only record the preferred timeline. Good example of converting nested arg data into a hierarchical track model.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/frame_timeline_track.ts`
- Purpose: renderer for the frame-timeline model table with classification-based coloring.
- Important symbols: fixed `ColorScheme` constants, `toColorScheme(classification)`, `createFrameTimelineTrack(trace, uri, tableName)`.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, `FrameTimelineSliceClassification`, and default slice coloring for `EXTEND_VSYNC`.
- Risks/study notes: no custom details panel, so the track is visualization-first. Classification values must stay aligned with the model enum.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/index.ts`
- Purpose: central plugin orchestrating all Chrome scroll-jank models, tracks, commands, and grouped workspace nodes.
- Important symbols: plugin `id`, dependency on `dev.perfetto.SqlModules`, `onTraceLoad()`, helper methods `addTopLevelScrollTrack`, `addEventLatencyTrack`, `addScrollJankV3ScrollTrack`, `addScrollTimelineTrack`, `addScrollTimelineV4Track`, `addVsyncTracks`, `registerShowFrameTimelinesCommand`.
- Dependencies/integration: imports nearly every local model/track helper plus `TrackNode`, `AsyncLazy`, `showModal`, `uuid.v4`.
- Risks/study notes: this is the integration hub. Command-driven frame timeline creation is cached with `AsyncLazy`, but each invocation still creates a new removable UI track URI over the same table.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/jank_colors.ts`
- Purpose: single-source jank color constant.
- Important symbols: `JANK_COLOR = makeColorScheme(new HSLColor([343, 100, 43]))`.
- Dependencies/integration: reused by multiple Chrome scroll-jank tracks.
- Risks/study notes: trivial module, but centralizes color consistency across related tracks.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_delta_graph.ts`
- Purpose: fetches scroll-offset/jank datasets and builds an ECharts scatter plot with jank intervals highlighted.
- Important symbols: query helpers `getInputScrollDeltas`, `getPresentedScrollDeltas`, `getPredictorJankDeltas`, `getJankIntervals`; rendering helpers `buildScrollOffsetsGraph`, `buildScrollGraphOption`, `buildOffsetData`.
- Dependencies/integration: uses Chrome scroll-jank stdlib modules, `EChartView`, chart option builder, and is embedded by `ScrollDetailsPanel`.
- Risks/study notes: timestamps are scaled by `/ 10e8` for chart axes, so callers must understand unit conversion. Filtering predictor deltas from presented deltas is O(n*m); acceptable for small datasets, but not optimized.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_details_panel.ts`
- Purpose: details panel for top-level Chrome scroll intervals, combining metadata, metrics, jank lists, and scroll-offset visualization.
- Important symbols: `Data`, `Metrics`, `JankSliceDetails`, `loadMetrics()` chain, `renderMetricsDictionary()`, `getDelayTable()`, and embedded `scrollDeltas` graph vnode.
- Dependencies/integration: queries `chrome_scrolls`, `chrome_scroll_stats`, `chrome_janky_frame_presentation_intervals`, and uses the graph helpers from `scroll_delta_graph.ts`.
- Risks/study notes: stores a Mithril vnode (`scrollDeltas`) as state, which the file itself flags as undesirable. Good study entry for how the plugin summarizes a scroll session end-to-end.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_cause_link_utils.ts`
- Purpose: resolves likely jank-cause threads/tracks and creates clickable links that focus the relevant area in the trace UI.
- Important symbols: `EventLatencyStage`, `EventLatencyCauseThreadTracks`, `getScrollJankCauseStage()`, `getEventLatencyCauseTracks()`, `getChromeCauseTracks()`, `getCauseLink()`.
- Dependencies/integration: depends on `ScrollJankCauseMap`, the stdlib helper module `chrome.scroll_jank.scroll_jank_cause_utils`, and trace selection/scroll APIs.
- Risks/study notes: returns human-readable error strings if track IDs cannot be mapped to registered track URIs. Thread grouping logic collects all track IDs per `utid`, which matters for multi-track selections.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_cause_map.ts`
- Purpose: singleton lookup table mapping EventLatency stage names to descriptions and possible jank-causing threads/processes.
- Important symbols: enums `CauseProcess` and `CauseThread`, `ScrollJankCause`, `EventLatencyStageDetails`, `ScrollJankCauseMap.initialize()`, `getEventLatencyDetails()`.
- Dependencies/integration: lazily populates from `chrome_scroll_jank_causes_with_event_latencies` via a Perfetto SQL module.
- Risks/study notes: callers must initialize before use; otherwise `ScrollJankCauseMap.instance` would be unset. Unknown process/thread strings are explicitly degraded to `UNKNOWN`.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_v3_details_panel.ts`
- Purpose: details panel for `chrome_janky_frame_presentation_intervals`, with links back to EventLatency and cause/subcause stages.
- Important symbols: `Data`, `load()`, `loadJankyFrames()`, `loadSlices()`, `hasCause()`, `hasSubcause()`, and `getLinksSection()`.
- Dependencies/integration: queries jank interval tables, raw `slice`, and uses `renderSliceRef` to jump to the plugin EventLatency track.
- Risks/study notes: SQL uses double-quoted string literals in a few places, relying on SQLite permissiveness. Cause/subcause matching looks up descendant slices by exact name, so naming mismatches will silently drop links.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_v3_track.ts`
- Purpose: renderer for jank-interval slices.
- Important symbols: `UNKNOWN_SLICE_NAME`, `JANK_SLICE_NAME`, SQL name construction combining cause and subcause, color selection based on substage if present.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, `JANK_COLOR`, `getColorForSlice`, and `ScrollJankV3DetailsPanel`.
- Risks/study notes: string parsing for color choice depends on the `"::"` separator and `" Jank"` suffix, so naming convention changes would break coloring semantics.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_details_panel.ts`
- Purpose: details panel for the v3-style scroll timeline model.
- Important symbols: `scrollUpdateData` structure, `queryScrollUpdateData()`, `renderSliceDetails()`, `renderScrollDetails()`, `renderReferences()`, and related-track/stdlib reference helpers.
- Dependencies/integration: ties the model table to `chrome_scroll_update_info`, related plugin tracks, shared reference utilities, and table-definition aware SQL refs.
- Risks/study notes: file clearly separates plugin-model fields from stdlib fields, which helps reasoning. Parent-vs-top-level behavior is driven entirely by `parentId`.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_model.ts`
- Purpose: builds the main scroll-timeline model table by combining `chrome_scroll_update_info` with step templates.
- Important symbols: `StepTemplate`, `ScrollUpdateClassification`, `SCROLL_TIMELINE_TABLE_DEFINITION`, `createScrollTimelineModel()`, `queryStepTemplates()`, `checkColumnNameIsValidOrReturnNull()`.
- Dependencies/integration: uses stdlib `chrome.chrome_scrolls`, `generateSqlWithInternalLayout`, `escapeQuery`, and local `rows()` helper.
- Risks/study notes: strong defensive design around template column-name validation because stdlib and plugin can evolve independently. Parent slices and stage slices are interleaved at even/odd depths, with plugin-assigned monotonically increasing IDs.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_track.ts`
- Purpose: renderer for the scroll timeline model with classification-based colors.
- Important symbols: fixed color constants, `toColorScheme()`, `createScrollTimelineTrack(trace)`, dataset schema including `classification` and `depth`.
- Dependencies/integration: uses `SCROLL_TIMELINE_TRACK`, `ScrollTimelineDetailsPanel`, `JANK_COLOR`, and default slice colorizer for step slices.
- Risks/study notes: top-level update color depends on highest-priority classification chosen in the model, not on composite labels alone.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_details_panel.ts`
- Purpose: details panel for the v4 frame-centric scroll timeline.
- Important symbols: `frameData`, `sliceDetails`, `queryFrameData()`, `querySliceDetails()`, `renderReferences()` with links to original slice, related tracks, and multiple stdlib tables.
- Dependencies/integration: joins plugin model rows with `chrome_scroll_jank_v4_results`, uses raw slice details rendering, and links to EventLatency and scroll timeline tracks.
- Risks/study notes: useful reference for preserving provenance from synthetic model rows back to original trace slices. Parent/child distinction is again controlled by `parentId`.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_model.ts`
- Purpose: creates the v4 frame-based timeline table from `chrome_scroll_jank_v4_results` and descendant slices.
- Important symbols: `ScrollFrameClassification`, `SCROLL_TIMELINE_V4_TABLE_DEFINITION`, `createScrollTimelineV4Model()`, CTEs `descendant_slices`, `max_depth`, `frame_layout`, `timeline_slices_without_id`, `timeline_slices_with_id`.
- Dependencies/integration: relies on stdlib `chrome.scroll_jank_v4`, layout helper SQL, and downstream v4 track/details components.
- Risks/study notes: depth calculation multiplies frame layout depth by `(max_depth + 1)` to reserve room for descendants under each frame. IDs are plugin-generated and intentionally unstable across recreations.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_v4_track.ts`
- Purpose: renderer for the v4 frame-based model.
- Important symbols: palette constants, `toColorScheme(classification)`, `createScrollTimelineV4Track(trace)`.
- Dependencies/integration: consumes `SCROLL_TIMELINE_V4_TRACK.tableName`, `ScrollFrameClassification`, and `ScrollTimelineV4DetailsPanel`.
- Risks/study notes: descendant slices intentionally fall back to default name-based coloring, while top-level frame classes get stable semantic colors.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_track.ts`
- Purpose: top-level scroll track over `chrome_scrolls`.
- Important symbols: `createTopLevelScrollTrack(trace, uri)`, SQL that assigns synthetic row-number IDs, retains raw scroll ID as `rawId`, and formats names as `Scroll <id>`.
- Dependencies/integration: uses `SliceTrack`, `SourceDataset`, and `ScrollDetailsPanel`.
- Risks/study notes: skips rows with null `id` to avoid broken details-panel linkage for traces starting mid-scroll. Distinction between synthetic `id` and underlying `rawId` matters.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/tracks.ts`
- Purpose: central track metadata/spec definitions for Chrome scroll-jank plugin tables and cross-track correlation subqueries.
- Important symbols: `TrackSpec`, constants `EVENT_LATENCY_TRACK`, `SCROLL_TIMELINE_TRACK`, `SCROLL_TIMELINE_V4_TRACK`, each with `tableName`, `uri`, `name`, `eventIdSqlSubqueryForEventLatency`.
- Dependencies/integration: imported by models, tracks, and details panels to avoid hard-coded duplication.
- Risks/study notes: doc comments are valuable here because they define intended cardinality between tracks. There is a typo in comments (`undeflying`) but no behavioral impact.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/utils.ts`
- Purpose: shared UI/SQL helpers for the scroll-jank plugin.
- Important symbols: URI constants, `renderSliceRef()`, `renderSqlRef()`, `trackEventRefTreeNode()`, `stdlibRef()`, `infoTooltip()`, `rows()`, `fromSqlBool()`.
- Dependencies/integration: bridges trace selection, SQL refs, extension-driven table tabs, SQL module metadata, and small conversion helpers.
- Risks/study notes: URI constants here use `perfetto.ChromeScrollJank#...`, while the main plugin registers `org.chromium.ChromeScrollJank#...`; that mismatch can break `renderSliceRef` navigation from panels using these constants. `rows()` is intentionally for small result sets only.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/utils_unittest.ts`
- Purpose: unit tests for `rows()` and `fromSqlBool()`.
- Important symbols: manual protobuf construction of a `QueryResult`, `createQueryResult`, and expectations covering mixed string/number/null cells plus SQLite-like boolean conversion.
- Dependencies/integration: tests only local utility behavior; no trace engine required.
- Risks/study notes: good reference for how query-result decoding is expected to behave, especially bigint/null handling in `rows()`.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/details.ts`
- Purpose: SQL-schema-driven details panel for `chrome_tasks` rows.
- Important symbols: `ChromeTasksDetailsPanel`, `Details` schema fields for task name, timing, process/thread refs, and slice ref.
- Dependencies/integration: uses the generic `Details` widget and common layout shell.
- Risks/study notes: minimal glue code; behavior mostly comes from the shared details framework.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/index.ts`
- Purpose: plugin that enumerates relevant Chrome task threads and creates one track per `utid`.
- Important symbols/config: query over `chrome_tasks`, ranking expressions for process/thread ordering, `group = new TrackNode({name: 'Chrome Tasks', isSummary: true})`, per-thread URI `org.chromium.ChromeTasks#thread.<utid>`.
- Dependencies/integration: depends on stdlib module `chrome.tasks`, `createChromeTasksThreadTrack`, `TrackNode`, and typed parsers like `STR_NULL`/`LONG_NULL`.
- Risks/study notes: `ctx.defaultWorkspace.addChildInOrder(group)` is called inside the loop, so the same group may be re-added repeatedly unless workspace logic deduplicates it. Ranking SQL is the key piece controlling visual ordering.

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/track.ts`
- Purpose: per-thread slice track for `chrome_tasks`.
- Important symbols: `createChromeTasksThreadTrack(trace, uri, utid)`, dataset source `chrome_tasks`, filter `{col: 'utid', eq: utid}`, details panel `ChromeTasksDetailsPanel`.
- Dependencies/integration: simple adapter from queryable task table to `SliceTrack`.
- Risks/study notes: assumes `chrome_tasks` exposes `id`, `ts`, `dur`, `name`, `utid` in stable form from the included module.

## `sources/perfetto/ui/src/plugins/org.chromium.ETM/index.ts`
- Purpose: small plugin that surfaces an ETM session counter as a timeline track.
- Important symbols: `ChromiumEtmPlugin`, static `id = 'org.chromium.ETM'`, SQL query selecting `ts, value` from `counter` joined to `counter_track` where `name = "ETMSession"`.
- Dependencies/integration: uses `CounterTrack.createMaterialized`, registers a summary group `ETM`, and adds one child track `ETM Session ID`.
- Risks/study notes: no guard for absent counters; track creation depends on underlying query returning something useful but otherwise stays harmless.

## `sources/perfetto/ui/src/plugins/org.chromium.LoadLine2/index.ts`
- Purpose: plugin that materializes LoadLine 2 metric/breakdown tables and exposes them as slice tracks when relevant traces are detected.
- Important symbols: `METRIC_QUERY`, `generateBreakdownQuery(metric)`, URIs for metric/visual/interactive tracks, `isLoadLineTrace()`, `prepareTables()`, `registerTrack()`, `addTracks()`.
- Dependencies/integration: uses stdlib module `chrome.loadline_2`, `SliceTrack`, `SourceDataset`, and workspace `TrackNode`s.
- Risks/study notes: `onTraceLoad()` calls `prepareTables(trace)` without `await`, then immediately registers tracks and adds nodes; that is a visible race risk. `addTracks()` nests breakdown tracks under the metric track node rather than under a dedicated summary group.

## `sources/perfetto/ui/src/plugins/org.chromium.MemorySnapshots/index.ts`
- Purpose: plugin that opens a persistent tab showing hierarchical memory snapshot nodes in a `DataGrid`.
- Important symbols: `UI_SCHEMA`, `createMemorySnapshotSchema(snapshotId)`, `SnapshotTab`, `MemorySnapshotsTab`, `renderSize()`, tab URI `org.chromium.MemorySnapshotsTab`.
- Dependencies/integration: uses `SQLDataSource`, datagrid schema APIs, `DetailsShell`, `Select`, and trace tabs API; queries `process_memory_snapshot`, `memory_snapshot_node`, `process`, and raw `args`.
- Risks/study notes: `loadSnapshots()` is invoked from `view()` and mutates component state asynchronously without visible redraw coordination, which may be fragile depending on Mithril integration. Snapshot-specific SQL schema is recreated per selected snapshot and supports parameterized arg extraction, which is the main implementation idea to study.
