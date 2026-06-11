## `sources/perfetto/ui/src/components/tracks/slice_track.ts`
- Purpose: generic `TrackRenderer` for slice-like timeline data backed by `SourceDataset`/trace-processor SQL, including duration slices, instant markers, hover/selection, tooltips, details panels, and optional collapsed nesting display.
- Important symbols/config: `SliceTrackAttrs` is the extension surface; key hooks are `colorizer`, `sliceName`, `sliceSubtitle`, `fillRatio`, `slicePattern`, `detailsPanel`, hover/click callbacks, `instantStyle`, and `sliceLayout`. `ColorVariant` plus `onUpdatedSlices()` drive highlight state. `generateRenderQuery()` normalizes datasets by synthesizing `id/layer/depth/dur`.
- Dependencies: heavy coupling to Perfetto trace infra (`Trace`, `QuerySlot`, `SerialTaskQueue`, `createVirtualTable`, `createPerfettoTable`, `SourceDataset`, `TimeScale`, renderer row-layout helpers). Rendering path mixes GPU/renderer primitives (`drawSlices`, `drawMarkers`) with direct canvas text/overlay drawing.
- Integration role: sits between abstract SQL datasets and concrete timeline UI. It builds mipmap/incomplete-slice temp tables once per dataset SQL, fetches buffered windows keyed by visible bounds/resolution, caches `DataFrame`, exposes selection details, and provides shell buttons for expand/collapse.
- Risks: SQL is assembled from dataset queries and callback-provided dataset definitions; correctness depends on valid schemas and safe upstream query construction. `findSlice()` is linear over visible slices/instants, so dense tracks may make mouse hit-testing expensive. Incomplete slices become `+Infinity` client-side and `next_ts` SQL-side; edge behavior depends on `next_ts` availability. `detailsPanel(sel as unknown as T)` is type-unsafe. `getSelectionDetails()` re-runs dataset query and relies on synthetic `ROW_NUMBER()` id stability.
- Study notes: `createMaterialized()` precomputes a render-ready table when repeated SQL expansion is undesirable. Depth auto-layout comes from SQL `internal_layout(...)` if the dataset lacks `depth`. Collapsed mode is asymmetric: row 0 stays full height, deeper rows compress to `COLLAPSED_ROW_HEIGHT`. Default hover highlighting matches hovered `id` and globally highlighted `title`.

## `sources/perfetto/ui/src/components/tracks/slice_track_details_panel.ts`
- Purpose: fallback details panel for `SliceTrack` when callers do not provide a custom panel.
- Important symbols/config: `SliceTrackDetailsPanel<T extends RowSchema>` renders `ID`, `Start time`, and `Duration` specially, then iterates `dataset.schema` keys excluding `id/ts/dur` and formats values with `sqlValueToReadableString`.
- Dependencies: Mithril UI widgets (`DetailsShell`, `GridLayout`, `Section`, `Tree/TreeNode`), trace-aware time/duration widgets (`Timestamp`, `DurationWidget`), `Time.fromRaw`, and `exists`.
- Integration role: used by `SliceTrack.detailsPanel()` as the default inspector surface for arbitrary dataset-backed tracks.
- Risks: only schema-declared fields are listed in the generic loop, so computed/extra row properties outside `dataset.schema` are ignored. Ordering is schema key order, not curated UX order.
- Study notes: the panel is intentionally “better than nothing”; it preserves dataset genericity rather than domain semantics.

## `sources/perfetto/ui/src/components/tracks/slice_track_unittest.ts`
- Purpose: regression tests for `generateRenderQuery()`.
- Important symbols/config: covers minimal schema, full schema passthrough, no `dur/depth`, auto-depth via `internal_layout(ts, dur)`, and nullable duration via `COALESCE(dur, -1)`.
- Dependencies: `SourceDataset`, query type markers `LONG`, `LONG_NULL`, `NUM`.
- Integration role: protects the SQL normalization contract that `SliceTrack` and `createMaterialized()` depend on.
- Risks: tests assert exact SQL string ordering, so harmless column reorderings will break them. They do not exercise runtime querying, only string generation.
- Study notes: the visible intended output order is schema-driven plus synthesized columns, not a canonical fixed projection independent of schema insertion order.

## `sources/perfetto/ui/src/components/tracks/track_data.ts`
- Purpose: tiny shared shape for track fetch results.
- Important symbols/config: `LIMIT = 10000`; `TrackData` contains `start`, `end`, `resolution`, `length`.
- Dependencies: only base time types.
- Integration role: legacy/common contract for controllers/fetchers in this area.
- Risks: comment notes intended refactor into `TrackController`; current standalone constant/interface may encourage loose coupling and duplicated semantics.
- Study notes: this file is purely declarative; no logic.

## `sources/perfetto/ui/src/components/tracks/track_helper.ts`
- Purpose: fetch-window helper that decides when to refetch timeline data as view bounds/resolution change.
- Important symbols/config: `TimelineFetcher<Data>` pads requests by one extra visible span on both sides, quantizes to `resolution`, caches `latestTimespan/latestResolution`, and exposes `invalidate()`.
- Dependencies: `BigintMath.quantFloor/quantCeil`, `TimeSpan`, `Time`, global `raf.scheduleCanvasRedraw()`.
- Integration role: stateful bridge between viewport motion and async data retrieval; avoids re-entering fetch work unless bounds/resolution escape cached request coverage.
- Risks: no cancellation or in-flight dedupe beyond serialized caller usage; overlapping `requestData()` calls can race logically. It tracks request coverage, not actual returned data coverage, so misuse of `doFetch()` could desync assumptions.
- Study notes: padding strategy is conservative prefetching for smooth pans; quantization ensures adjacent requests line up with bucket resolution.

## `sources/perfetto/ui/src/components/tracks/visualized_args_track.ts`
- Purpose: specialized slice track factory for “visualized args” overlays derived from `slice` + `args`.
- Important symbols/config: `createVisualizedArgsTrack()` builds a materialized `SliceTrack` querying `args.display_value as name`, filters by `track_id`, uses `ThreadSliceDetailsPanel`, and computes `fillRatio` from `thread_dur / dur`.
- Dependencies: `SliceTrack.createMaterialized`, `SourceDataset`, `BigintMath.ratio`, `clamp`, `Button`, `Icons.Close`.
- Integration role: converts an argument key into a reusable per-track visualization inserted near existing thread slice tracks.
- Risks: SQL interpolates `argName` directly into the query string; safety depends on trusted upstream values. `fillRatio` only handles positive `dur` and non-null `thread_dur`, otherwise defaults to 1.
- Study notes: materialization is sensible here because the raw query joins `slice` and `args`; precomputing avoids repeated join cost during timeline rendering.

## `sources/perfetto/ui/src/components/tracks/visualized_args_tracks.ts`
- Purpose: enumerates relevant tracks for an argument and inserts corresponding visualized-arg tracks into the workspace.
- Important symbols/config: `addVisualizedArgTracks()` queries distinct `track_id`, registers each renderer, creates `TrackNode` labeled with the arg and chip `arg`, and wires `onClose` to remove all tracks added for that argument.
- Dependencies: `uuidv4`, `Trace`, `TrackNode`, `SLICE_TRACK_KIND`, `createVisualizedArgsTrack`.
- Integration role: workspace orchestration layer around the track factory above.
- Risks: SQL also interpolates `argName` directly. Track insertion depends on finding an existing slice track with matching `trackIds`; if none exists, the renderer is still registered but no workspace node is added. `onClose` removes UI nodes, but renderer lifecycle cleanup is not shown here.
- Study notes: insertion is “before corresponding thread slice track”, so the UX is intentionally contextual rather than adding tracks to a global group.

## `sources/perfetto/ui/src/components/widgets/charts/bar_chart.ts`
- Purpose: Mithril/ECharts bar-chart component supporting single-series and stacked/grouped bars, vertical/horizontal orientation, brush selection, and local aggregation utility.
- Important symbols/config: `BarChartAttrs` covers labels, formatting, colors, log scale, integer ticks, grid lines, brush callbacks, controlled selection, and legend position. `aggregateBarChartData()` groups raw items and applies `ChartAggregation`.
- Dependencies: `EChartView`, chart option builders, brush helpers, `percentile()`.
- Integration role: reusable chart primitive for Perfetto’s generic chart widgets; it delegates async data acquisition to loaders and only handles option/event assembly.
- Risks: stacked mode aligns series by formatted label strings, so formatting collisions can merge distinct raw labels. Brush selection on stacked charts uses flattened unique item labels, not raw axis indices per series. Tooltip customization is minimal for stacked charts.
- Study notes: selection highlighting is implemented by per-item `itemStyle` override using `SELECTION_COLOR`; stacked charts skip this path. Aggregation semantics treat `'ANY'` like `'MIN'` in `aggregate()`.

## `sources/perfetto/ui/src/components/widgets/charts/bar_chart_loader.ts`
- Purpose: SQL-backed loader for bar charts, including optional stacked series.
- Important symbols/config: `SQLBarChartLoader` extends `SQLChartLoader`; `buildQueryConfig()` emits aggregated queries over one dimension plus optional `seriesColumn`; `BarChartLoaderConfig` provides aggregation, top-N limit, and dimension filter.
- Dependencies: `ChartSource`/`SQLChartLoader`, `inFilter`, TP query iteration types.
- Integration role: server-side aggregation/caching layer feeding `BarChart`.
- Risks: stacked parsing assumes `ChartSource` aliases `_dim` and `_dim_1` exactly; changes in aliasing conventions would break it. Null dimension/series values are normalized to literal `'(null)'`, which is user-visible and collapses actual string `'(null)'`.
- Study notes: for stacked results, `items` is intentionally empty and `series` carries all data.

## `sources/perfetto/ui/src/components/widgets/charts/boxplot.ts`
- Purpose: boxplot chart component rendering `[min, q1, median, q3, max]` distributions by category.
- Important symbols/config: `BoxplotItem`, `BoxplotData`, `BoxplotAttrs`; `buildBoxplotOption()` supports orientation, value formatting, and grid lines.
- Dependencies: `EChartView`, axis/grid/tooltip builders, `formatNumber`.
- Integration role: pure presentation layer for already-computed boxplot stats.
- Risks: tooltip indexing relies on ECharts’ boxplot `params.value` shape where axis index may be prepended; the formatter defensively falls back across offsets but remains ECharts-shape-sensitive.
- Study notes: value axis uses `scale: true`, intentionally avoiding forced zero-baseline.

## `sources/perfetto/ui/src/components/widgets/charts/boxplot_loader.ts`
- Purpose: SQL loader that approximates quartiles in SQLite using window functions and conditional aggregation.
- Important symbols/config: `SQLBoxplotLoader.use()` builds `_src/_stats/_ranked/_quartiles` CTEs; categories are sorted by median descending; default limit is 20.
- Dependencies: `QuerySlot`, `Engine`, TP iterators, `validateColumnName`.
- Integration role: computes boxplot summary stats directly in SQL for chart consumption.
- Risks: quartiles are rank-based approximations (`CAST((_cnt + 1) * p AS INT)`) rather than continuous interpolation; results may differ from statistical packages. Loader does not expose filters beyond limit.
- Study notes: values are cast to `REAL` and categories to `TEXT`, making the output insensitive to original SQL types.

## `sources/perfetto/ui/src/components/widgets/charts/cdf_loader.ts`
- Purpose: SQL-backed loader for cumulative distribution function line charts.
- Important symbols/config: `SQLCdfLoader` requests sorted point values, optionally broken down by series, then `parseCdfResult()` computes cumulative percentages in JS.
- Dependencies: `ChartSource`/`SQLChartLoader`, `rangeFilters`, `LineChartData`.
- Integration role: hybrid loader: SQL handles filtering/sorting/optional series split, JS handles CDF post-processing.
- Risks: CDF percentages are based on fetched points after `maxPointsPerSeries` limiting; very large capped datasets produce approximate rather than full CDFs. Empty series would yield division by zero if present, though parsing only emits series that have values.
- Study notes: when no series column is provided, the series name is hardcoded to `'CDF'`.

## `sources/perfetto/ui/src/components/widgets/charts/chart_option_builder.ts`
- Purpose: shared utilities for building consistent ECharts option fragments and measuring axis labels.
- Important symbols/config: `buildAxisOption`, `buildGridOption`, `buildTooltipOption`, `buildBrushOption`, `buildLegendOption`, `buildSelectionMarkArea`, `buildChartOption`; constants include `AXIS_LABEL_FONT_SIZE` and `SELECTION_COLOR`.
- Dependencies: `assertUnreachable`, `LegendPosition`, `EChartsCoreOption`.
- Integration role: centralizes non-theme chart option policy so chart components stay small and consistent.
- Risks: `collectYAxisLabels()` heuristically extracts values from series shapes; unusual series data formats will be ignored, affecting auto-spacing in `EChartView`. `generateNiceTicks()` is approximate and only for width estimation, not authoritative scale logic.
- Study notes: theme colors are deliberately excluded here and injected later by `EChartView`/theme resolution.

## `sources/perfetto/ui/src/components/widgets/charts/chart_option_builder_unittest.ts`
- Purpose: tests formatting helpers and Y-axis label extraction heuristics.
- Important symbols/config: covers `formatLabel`, `generateNiceTicks`, and `collectYAxisLabels` across numeric, category, pair-array, boxplot-array, and `{value}` object series data.
- Dependencies: helper functions from `chart_option_builder.ts`.
- Integration role: protects the auto-layout support code used by `EChartView.autoAdjustGridSpacing()`.
- Risks: tests validate broad properties rather than exact tick lists in most cases, so subtle layout regressions may still pass.
- Study notes: explicit boxplot coverage shows the intent to scan all numbers in array-valued data, not just first elements.

## `sources/perfetto/ui/src/components/widgets/charts/chart_sql_source.ts`
- Purpose: generic SQL query builder and loader base for chart widgets, supporting aggregated, points, and histogram query modes.
- Important symbols/config: `ChartSource`, discriminated `QueryConfig` union, `SQLChartLoader<TConfig,TData>`, filter helpers `inFilter/rangeFilters`, and `chartFilterToSql()` NULL-aware IN/NOT IN handling.
- Dependencies: `QuerySlot`, `filterToSql`, `sqlAggregateExpr`, `validateColumnName`, `Filter`, `Engine`.
- Integration role: foundational abstraction for nearly all SQL-backed chart loaders in this subset; it standardizes aliasing (`_dim`, `_value`, `_series`), caching, and SQL generation.
- Risks: query strings are composed by interpolation; safety depends on validated column names plus trusted base SQL/filter serialization. `buildTopNWithOther()` collapses leftovers by first dimension only and uses `SUM()` on measure aliases, which assumes additive semantics are acceptable. `buildStrideSampledPoints()` samples by row stride, not importance-preserving downsampling.
- Study notes: scalar aggregation with zero dimensions is supported. COUNT is special-cased as `COUNT(*)`, unlike other aggregations. Histogram mode supports caller-specified bucket size/min boundary to keep UI bucket edges stable.

## `sources/perfetto/ui/src/components/widgets/charts/chart_sql_source_unittest.ts`
- Purpose: broad SQL-generation test suite for `ChartSource`.
- Important symbols/config: covers schema/column validation, aggregated queries, top-N-with-other, hierarchical per-group limiting, points queries, stride sampling, histogram queries, filters, aliases, and edge cases.
- Dependencies: `ChartSource`, config/schema types.
- Integration role: serves as the executable specification for generated SQL shapes and alias conventions relied upon by loader parsers.
- Risks: exact/substring SQL assertions are brittle to harmless formatting or aliasing refactors. Tests do not execute against SQLite/trace-processor, so semantic SQL validity is only indirectly checked.
- Study notes: coverage confirms intended behaviors like NULL-aware `in` handling being emitted through WHERE clauses and hierarchical queries using `_rank`.

## `sources/perfetto/ui/src/components/widgets/charts/chart_theme.ts`
- Purpose: reads Perfetto CSS variables into a chart-theme object.
- Important symbols/config: `ChartThemeColors` and `getChartThemeColors(el)`; reads `--pf-chart-color-1..8`, text/border/background/accent colors, and `--pf-font-compact`.
- Dependencies: DOM `getComputedStyle`.
- Integration role: theme bridge consumed by `EChartView` and resolver hooks like gauge/sankey/histogram palette customization.
- Risks: assumes CSS variables are defined on or above the provided element; missing vars yield empty strings except font family fallback to `sans-serif`.
- Study notes: chart color palette size is fixed at 8 in this helper.

## `sources/perfetto/ui/src/components/widgets/charts/chart_utils.ts`
- Purpose: small shared chart utilities for formatting, aggregation typing, percentile calculation, SQL identifier validation, and ECharts brush extraction.
- Important symbols/config: `ChartAggregation`, `formatNumber`, `isIntegerAggregation`, `percentile`, `validateColumnName`, `extractBrushRange`, `extractBrushRect`.
- Dependencies: datagrid `AggregateFunction`; re-exports `EChartBrushEndParams`.
- Integration role: low-level support used across chart builders/loaders/components.
- Risks: `validateColumnName` permits only simple identifiers, so it intentionally rejects quoted or dotted names. `percentile` sorts a copied array each call; fine for UI-sized data, not large repeated workloads.
- Study notes: brush helpers are intentionally tolerant of loosely typed event payloads.

## `sources/perfetto/ui/src/components/widgets/charts/chart_utils_unittest.ts`
- Purpose: unit tests for `percentile()`.
- Important symbols/config: checks empty input, singletons, P0/P100, even/odd median behavior, interpolation, unsorted input, and immutability.
- Dependencies: `percentile`.
- Integration role: locks in interpolation semantics for bar-chart percentile aggregations and any other consumers.
- Risks: no tests for out-of-range percentiles or NaN-containing arrays.
- Study notes: current implementation is linear interpolation on sorted values, not nearest-rank.

## `sources/perfetto/ui/src/components/widgets/charts/charts.scss`
- Purpose: stylesheet for generic chart containers, popup tooltips, and `EChartView` loading/empty/canvas states.
- Important symbols/config: `.pf-chart`, `.pf-chart-popup`, `.pf-echart-view`, modifier `--fill-parent`, hidden canvas modifier, loading/empty typography.
- Dependencies: CSS variables such as `--pf-color-text-muted`.
- Integration role: base styling imported by `common.ts` so chart widgets share layout and state presentation.
- Risks: ECharts canvas is hidden via `display: none` during loading/empty; `EChartView` compensates with resize/init logic, but incorrect lifecycle ordering could still yield size issues.
- Study notes: popup text classes explicitly use `cursor: text`, implying selectable tooltip content.

## `sources/perfetto/ui/src/components/widgets/charts/common.ts`
- Purpose: tiny shared entrypoint for chart styles and legend-position typing.
- Important symbols/config: imports `./charts.scss`; exports `LegendPosition = 'top' | 'right' | 'bottom'`.
- Dependencies: SCSS side effect.
- Integration role: ensures consumers pulling common chart types also pull shared styling.
- Risks: none beyond side-effect import expectations.
- Study notes: legend-position domain is intentionally small and matches `buildLegendOption()` branches.

## `sources/perfetto/ui/src/components/widgets/charts/datagrid_chart.ts`
- Purpose: wraps the existing `DataGrid` as a chart-like widget for tabular outputs.
- Important symbols/config: `DatagridChartData`, `DatagridChartAttrs`, `buildSchemaFromColumns()`.
- Dependencies: `DataGrid`, `SchemaRegistry`, query-result `Row`.
- Integration role: lets chart surfaces fall back to raw tables while reusing Perfetto’s datagrid renderer.
- Risks: `onRowClick` attr is declared but not wired into `DataGrid` here. Returning `undefined` for loading and empty states means no spinner/empty UI unlike ECharts-based widgets.
- Study notes: readonly row arrays are cast to mutable because `DataGrid` only reads them.

## `sources/perfetto/ui/src/components/widgets/charts/echart_view.ts`
- Purpose: central ECharts/Mithril integration layer with theme registration, auto grid spacing, resize handling, loading/empty states, and event binding.
- Important symbols/config: `EChartViewAttrs`, `EChartEventHandler`, `resolveOption`, `activeBrushType`; one-time `ensureEChartsSetup()` registers all supported ECharts chart/component types. `autoAdjustGridSpacing()` measures y-axis labels to set `grid.left` and `nameGap`.
- Dependencies: ECharts core/charts/components/renderers, `getChartThemeColors`, `SimpleResizeObserver`, `Spinner`, DOM canvas text measurement helpers, Mithril redraw.
- Integration role: every ECharts-based chart in this subset goes through this component; it is the theme and lifecycle authority.
- Risks: option-change detection uses `JSON.stringify(resolvedOption)`, which can be expensive and sensitive to non-JSON-safe values or key-order churn. Theme change detection hashes a subset of theme fields. Handler wrapping always calls `m.redraw()`, which may be excessive for high-frequency events. `applyResolveOption()`/theme resolvers mutate or replace options depending on caller behavior.
- Study notes: charts are lazily initialized only when an option exists because hidden canvases initialize at `0x0`. Auto-spacing intentionally skips dual-axis `yAxis` arrays.

## `sources/perfetto/ui/src/components/widgets/charts/gauge.ts`
- Purpose: single-value gauge widget built on ECharts gauge series.
- Important symbols/config: `GaugeAttrs` includes bounds, diameter, formatting, height/fill. `applyGaugeTheme()` patches gauge-specific color fields that ECharts theme objects do not cover.
- Dependencies: `EChartView`, `SingleValueData` loader type, chart theme colors.
- Integration role: specialized presentation component for aggregated KPIs.
- Risks: placeholder colors are hardcoded and rely on `resolveOption` patching to theme-aware values. Empty state is `data === undefined && !isPending`; a numeric zero value is displayed normally.
- Study notes: `detail.formatter` closes over preformatted text rather than formatting the callback input, so value display is tied to current render data.

## `sources/perfetto/ui/src/components/widgets/charts/heatmap.ts`
- Purpose: categorical heatmap widget with optional rectangular brush selection and highlighted selected cells.
- Important symbols/config: `HeatmapData` uses explicit label arrays plus `[xIndex, yIndex, value]` triples; `HeatmapAttrs.selection` is controlled by label sets, not indices.
- Dependencies: `EChartView`, `extractBrushRect`, axis/grid/brush builders, `SELECTION_COLOR`.
- Integration role: presentation layer for aggregated 2D categorical data from loaders or callers.
- Risks: selection highlighting matches labels, so duplicate labels would be ambiguous. Brush indices are rounded from ECharts coord ranges; edge interactions may select adjacent categories depending on brush geometry.
- Study notes: visual map is vertical and fixed to the right via `grid.right: 80`.

## `sources/perfetto/ui/src/components/widgets/charts/heatmap_loader.ts`
- Purpose: SQL-backed heatmap data loader aggregating a numeric measure by X/Y categorical dimensions.
- Important symbols/config: `SQLHeatmapLoader.use()` computes `_src`, then top X and top Y categories separately by total value, then returns only their intersections; `parseHeatmapResult()` assigns stable indices in first-seen order.
- Dependencies: `QuerySlot`, `sqlAggregateExpr`, TP iterators, `validateColumnName`.
- Integration role: database-side reduction before feeding `HeatmapChart`.
- Risks: top-X and top-Y are chosen independently, so some globally important cells may be dropped if their row/column totals are weaker. Output order is SQL `ORDER BY _x, _y`, not ranking order in `_top_x/_top_y`.
- Study notes: min/max are computed from returned cells only, so visual scale reflects post-limit data, not the full source.

## `sources/perfetto/ui/src/components/widgets/charts/histogram.ts`
- Purpose: histogram widget with optional brush selection, bucket highlighting, NULL bar support, and theme-palette-based per-bucket coloring.
- Important symbols/config: `HistogramAttrs` includes selection range, `bucketColor` callback, log Y scale, dimension/value formatters. `resolveBucketColors()` replaces sentinel palette indices with actual theme colors.
- Dependencies: `EChartView`, `buildChartOption`, `SELECTION_COLOR`, histogram loader types.
- Integration role: rendering layer for both in-memory and SQL histogram loaders.
- Risks: brush selection maps category indices back to numeric bucket boundaries only for regular buckets; NULL bar is displayed but not brush-selectable. Theme palette indexing uses mutation of `itemStyle`.
- Study notes: tooltip percentages include `nullCount` in the denominator, so regular bucket percentages are percentages of total including nulls.

## `sources/perfetto/ui/src/components/widgets/charts/histogram_loader.ts`
- Purpose: histogram computation utilities plus in-memory and SQL-backed loaders.
- Important symbols/config: `computeHistogram()` handles null/non-numeric counts, fixed bucket size/count or Terrell-Scott auto-binning, integer snapping, and same-value edge cases. `InMemoryHistogramLoader` caches by JSON config. `SQLHistogramLoader` delegates bucketing to `ChartSource` histogram mode.
- Dependencies: `ChartSource`/`SQLChartLoader`, `rangeFilters`, TP query iteration.
- Integration role: canonical histogram data source layer for UI widgets.
- Risks: SQL loader does not compute `nullCount`/`nonNumericCount`; those remain zero. `SQLHistogramLoader.buildQueryConfig()` accepts `maxValue` in config but does not pass it into `QueryConfig`, so upper-bound pinning is not implemented here. In-memory filtering excludes values outside `[min,max]`, while SQL fixed-bucket mode clamps out-of-range values into edge buckets; semantics differ.
- Study notes: `extraCacheKey()` adds `integer` because it affects client-side bucket boundary reconstruction even when SQL is unchanged.

## `sources/perfetto/ui/src/components/widgets/charts/line_chart.ts`
- Purpose: general multi-series line chart with optional brushing, selection shading, legend, stacked-area mode, grid lines, markers metadata, and click callbacks.
- Important symbols/config: `LineChartAttrs` is extensive; `buildLineOption()` converts points to `[x,y]`, uses `buildSelectionMarkArea()` on the first series, and switches x-axis to `time` when stacked to satisfy ECharts behavior.
- Dependencies: `EChartView`, option builders, `LegendPosition`, `formatNumber`, brush helpers.
- Integration role: core time/sequence visualization primitive for multiple loaders, including CDF.
- Risks: `markers` attr is declared but not rendered anywhere in this visible file. Stacked mode assumes aligned X domains across series but does not validate. `onSeriesClick` only returns series name, not point context.
- Study notes: legend defaults to visible only when multiple series exist. `scaleAxes` allows non-zero-baseline plots.

## `sources/perfetto/ui/src/components/widgets/charts/line_chart_loader.ts`
- Purpose: SQL-backed loader for line charts with optional series grouping and client-side downsampling.
- Important symbols/config: `SQLLineChartLoader` builds points queries over `_x/_y/_series`; if no series column exists it explicitly selects `NULL AS _series` so parser schema is stable. `downsample()` keeps first/last points and evenly sampled intermediates.
- Dependencies: `ChartSource`/`SQLChartLoader`, `rangeFilters`, TP iterators, line-chart data types.
- Integration role: acquisition/caching layer feeding `LineChart`.
- Risks: downsampling is naive stride sampling in JS after fetch, so it can hide spikes and still transfer all rows. Unlike other loaders, `maxPoints` does not influence generated SQL.
- Study notes: default series name is `yColumn` when no grouping column is configured.

## `sources/perfetto/ui/src/components/widgets/charts/pie_chart.ts`
- Purpose: pie/donut chart widget with legend, optional percent labels, and slice click callbacks.
- Important symbols/config: `PieChartAttrs` supports `innerRadiusRatio`, legend position, label display, and value formatting. Non-positive slices are filtered out before rendering.
- Dependencies: `EChartView`, `buildLegendOption`, `buildTooltipOption`, `EChartClickParams`.
- Integration role: categorical proportion visualization for aggregated loader outputs.
- Risks: slices with `value <= 0` silently disappear, which may hide data issues. Empty state depends on post-filtered slices, not raw input.
- Study notes: when legend is on the right, pie center shifts left and radius shrinks to leave space.

## `sources/perfetto/ui/src/components/widgets/charts/pie_chart_loader.ts`
- Purpose: SQL-backed loader for pie chart data with optional top-N-plus-other behavior.
- Important symbols/config: `SQLPieChartLoader.buildQueryConfig()` emits one-dimension aggregated query, toggling `includeOther` whenever `limit` is set.
- Dependencies: `ChartSource`/`SQLChartLoader`, `inFilter`, TP iterators.
- Integration role: server-side aggregation layer for `PieChart`.
- Risks: filter type excludes `null` values unlike bar/sankey helpers here, so NULL-targeted filtering is not supported via config. `'(null)'` normalization has the same collision caveat as other loaders.
- Study notes: “Other” collapsing semantics are inherited entirely from `ChartSource`.

## `sources/perfetto/ui/src/components/widgets/charts/sankey.ts`
- Purpose: Sankey chart widget for flow graphs with node click callbacks and theme-aware label coloring.
- Important symbols/config: `SankeyData` consists of `nodes` and weighted `links`; tooltip shows edge percentage relative to total source outflow.
- Dependencies: `EChartView`, `buildTooltipOption`, chart theme colors.
- Integration role: presentation layer for flow data produced by loaders.
- Risks: `SankeyNode.color` exists in the model but is not applied in `buildSankeyOption()`. Node tooltip uses `params.value`, whose meaning depends on ECharts’ sankey aggregation behavior.
- Study notes: layout is frozen with `layoutIterations: 0` and `draggable: false`, favoring deterministic display over iterative refinement.

## `sources/perfetto/ui/src/components/widgets/charts/sankey_loader.ts`
- Purpose: SQL-backed loader that aggregates source-target-value triplets into Sankey nodes and links.
- Important symbols/config: `SQLSankeyLoader.buildQueryConfig()` uses two dimensions aliased as `_source`/`_target` and one aggregated measure; config supports source/target filters and row limit.
- Dependencies: `ChartSource`/`SQLChartLoader`, `inFilter`, TP iterators.
- Integration role: data acquisition and aggregation layer for `Sankey`.
- Risks: `limit` truncates aggregated links by value descending before node construction, so the displayed graph can omit smaller but structurally important paths. Nodes are deduced only from returned links.
- Study notes: null source/target values are normalized to `'(null)'`, making them visible graph nodes rather than dropped rows.
