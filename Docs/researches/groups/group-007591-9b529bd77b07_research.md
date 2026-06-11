## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/pbtxt_import_unittest.ts`
- Purpose: exhaustive Vitest coverage for pbtxt import/conversion helpers, especially `detectAndWrapPbtxt`, `decomposeStructuredQuery`, `templateSpecToMetricsState`, `metricSpecToMetricsState`, and `buildNodesFromTemplateSpec`.
- Important symbols/configuration: uses generated `protos`, `NodeType`, `deserializeState`, `registerCoreNodes`, mocked `SqlModules`, mocked `Trace`, and `PerfettoSqlType` fixtures to validate both raw graph construction and hydrated-node validation.
- Dependencies/integration: exercises import code against Data Explorer graph concepts (`Table`, `Filter`, `Aggregation`, `Join`, `Metrics`, etc.), JSON serialization/deserialization, and node registry registration.
- Locked behaviors: source selection fallbacks (`table` vs `sql`), chaining order (`filter -> group_by -> sort -> limit`), filter-group lowering, shared-query resolution via `innerQueryId`, metrics/template field mapping, ignored proto fields, and layout assignment only for source/root nodes.
- Risks: this suite is large and behaviorally dense; small importer changes can break many expectations. Some assertions encode implementation details like skipped redundant `select_columns`, root-node composition, or defaulting unknown filter ops to `=`.
- Study notes: the end-to-end tests are the best specification of the importer contract, especially around join fixups, checked columns, protobuf empty-string alias handling, and the distinction between dockable nodes and positioned nodes.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/builder.scss`
- Purpose: top-level SCSS aggregator and layout styling for the Data Explorer query builder shell, side panels, floating controls, landing/navigation cards, examples modal, and error popup.
- Important symbols/configuration: CSS custom property `--pf-qb-side-panel-width: 60px` is explicitly shared with TypeScript; main area uses a 4-column grid (`graph`, `resize handle`, `explorer`, `side panel`).
- Dependencies/integration: imports all major sub-stylesheets (`graph`, `node_box`, node-specific SCSS, widgets, join/table/function lists), so it acts as the styling entrypoint for the builder UI.
- Risks: TS/SCSS coupling on side panel width can drift. Some widths/heights are hard-coded (`60px` buttons, `280px` recent graph scroll area, `800px` example grid max), so responsive behavior depends on surrounding layout holding up.
- Study notes: `explorer-collapsed` only hides the resize handle and explorer border; width is controlled from TS inline styles, not SCSS.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/builder.ts`
- Purpose: main Mithril container for the query builder UI; coordinates graph display, selected-node explorer, results drawer, manual execution, query/result state, and keyboard-triggered execution.
- Important symbols/configuration: `BuilderAttrs`, `SelectedView`, sidebar width bounds (`250/500/800`), `SIDE_PANEL_WIDTH = 60`, `drawerVisibility`, `query`, `response`, `dataSource`, `selectedNode`, and `onNodeQueryAnalyzed` stale-callback guard.
- Dependencies/integration: composes `Graph`, `NodePanel`, `ResultsPanel`, `DrawerPanel`, `ResizeHandle`, `NavigationSidePanel`, `SQLDataSource`, and `QueryExecutionService`; uses graph utilities for downstream invalidation and full-node enumeration.
- Execution model: manual runs call `queryExecutionService.processNode(..., {manual: true})`; automatic analysis/execution is surfaced through `NodePanel` callbacks. Successful execution materializes a table-backed `SQLDataSource`.
- Risks: state is split across builder, node panel, and query execution service; race prevention depends on `callbackNode === this.previousSelectedNode`. Collapsed explorer behavior and sidebar width restoration are UI-stateful and easy to regress.
- Study notes: `handleExecutionSuccess` is the main bridge from materialized query results to datagrid rendering; `setNodeIssuesFromResponse` is where validation, warnings, and “no rows” become persistent UI issues.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_column_formatters.ts`
- Purpose: shared helpers for chart-oriented column typing and human-friendly formatting.
- Important symbols/configuration: `isIntegerColumn`, `getColumnTypeKind`, `getNumericFormatter`, `buildCellFormatters`.
- Dependencies/integration: depends on `ChartColumnProvider.sourceCols`, `underlyingSqlType`, `PerfettoSqlType`, and `Duration.humanise`; reused by chart renderers and likely datagrid/chart display paths.
- Behavior: only `timestamp` and `duration` kinds get special formatting; integer detection relies on `underlyingSqlType(...) === 'INTEGER'`.
- Risks: formatting assumes numeric inputs can be rounded to `bigint` for duration formatting; other numeric semantic types are ignored.
- Study notes: this file centralizes time-like formatting, so adding more semantic SQL types should likely start here.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_config_popup.ts`
- Purpose: renders the per-chart settings form popup for editing `ChartConfig`.
- Important symbols/configuration: `pickMeasureColumn`, `ChartConfigPopupContext`, `ChartConfigPopupOptions`, `renderChartConfigPopup`; supports chart type, primary column, Y column, aggregation, measure column, series/group, size, orientation, and histogram bin count.
- Dependencies/integration: uses `ChartColumnProvider`, chart type registry (`CHART_TYPES`, `getChartTypeDefinition`, `isValidChartType`), `Select`, `Form`, and `FormLabel`.
- Behavior: adapts visible controls to chart capabilities, preserves/repicks `measureColumn` on aggregation changes, and hides chart-type selection when requested.
- Risks: config updates are incremental and permissive; invalid combinations are mostly prevented by UI filtering, not by strong typing here. Bin count parsing silently clears invalid input.
- Study notes: `COUNT_DISTINCT` is treated specially because it can use any column; numeric aggregations require numeric chartable columns.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_data_loader.ts`
- Purpose: small helper to fetch raw table rows for chart/datagrid use.
- Important symbols/configuration: `DataGridRow`, `DataGridResult`, `loadDatagridData(engine, tableName, limit = 100)`.
- Dependencies/integration: uses `Engine.query`, `QueryResult.columns()`, and iterator access via `result.iter({})`.
- Behavior: issues `SELECT * FROM ${tableName} LIMIT ${limit}`, materializes rows into plain objects, and reports `totalCount` as loaded row count.
- Risks: `totalCount` is not actual table cardinality, only fetched row count. SQL interpolation is safe only because caller guarantees trusted materialized table names.
- Study notes: this is intentionally minimal and does not handle pagination, filtering, or large result sets.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_renderers.ts`
- Purpose: chart rendering and loader lifecycle helpers for all supported chart types.
- Important symbols/configuration: `ChartLoaderEntry`, `ChartColumnProvider`, `ChartRenderContext`, `disposeChartLoaders`, `buildLoaderCacheKey`, `createChartLoaders`, `renderChartByType`, plus per-chart renderer functions.
- Dependencies/integration: binds Data Explorer chart configs to SQL-backed chart loaders (`SQLBarChartLoader`, `SQLHistogramLoader`, etc.) and widget components (`BarChart`, `Histogram`, `LineChart`, `Treemap`, `Scorecard`, etc.).
- Behavior: each chart type creates a loader with a `SELECT * FROM ${table}`-style query, then maps config to widget props and filter callbacks. Brush/click handlers feed back into node filters through `clearChartFiltersForColumn`, `setBrushSelection`, and `addRangeFilter`.
- Risks: cache key excludes some runtime options like bin count extras unless supplied by caller; correct disposal is critical to avoid stale subscriptions. Brush conversion heuristics convert numeric-looking labels back to numbers and may be fragile for stringified numeric formats.
- Study notes: `heatmap` coerces unsupported aggregations to `SUM`; `scorecard` defaults to `COUNT_DISTINCT`; duration/timestamp formatting is delegated to `chart_column_formatters`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_type_picker.ts`
- Purpose: renders a chart-type picker grid with SVG previews.
- Important symbols/configuration: `CHART_PREVIEW_RENDERERS`, `renderChartTypePickerGrid`, and `renderChartTypeCard`.
- Dependencies/integration: uses `ChartType`, `CHART_TYPES`, and `ChartTypeDefinition`; styling hooks rely on CSS classes like `.pf-chart-type-picker__card` and theme CSS variables.
- Behavior: each chart type has a schematic inline SVG preview using CSS-variable colors applied through inline styles because SVG presentation attributes do not resolve `var()`.
- Risks: preview set must stay in sync with supported `ChartType` values; missing renderer coverage would be compile-time relevant because of `Record<ChartType, ...>`.
- Study notes: selected-state styling is purely class-based via `pf-selected`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_view.ts`
- Purpose: Mithril component for displaying, editing, resizing, adding, duplicating, deleting, and reordering charts attached to a `VisualisationNode`.
- Important symbols/configuration: `ChartViewAttrs`, internal `ChartViewState`, `resolveTableName`, `ensureLoader`, `getGridClass`, `getDefaultChartWidth`, `editingChartId`, drag/drop state, `tableName`.
- Dependencies/integration: uses `VisualisationNode` chart APIs, `QueryExecutionService.getTableName`, chart renderers/config popup/type picker, `ResizeHandle`, `Card`, `Popup`, `Button`, and `EmptyState`.
- Behavior: lazily resolves the materialized table name, recreates loaders when config-derived cache keys change, and renders a chart grid whose layout depends on chart count. Each chart card supports inline rename and horizontal width resizing.
- Risks: table-name resolution is async and eventually consistent; repeated redraws rely on the `isResolvingTableName` flag to avoid overlap. Loaders are keyed by config id, so incorrect id reuse would leak state across charts.
- Study notes: charts without `column` show an inline column picker rather than a broken chart; custom widths are stored per-chart via `widthPx`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/cleanup_manager.ts`
- Purpose: central cleanup coordinator for Data Explorer node resources and materialized-query state.
- Important symbols/configuration: `CleanupManager`, `isDisposable`, `cleanupNode`, `cleanupNodes`, `cleanupAll`.
- Dependencies/integration: works with `QueryNode` and `QueryExecutionService`; assumes some nodes may implement a `dispose()` pattern.
- Behavior: per-node cleanup calls `dispose()` if present, catches dispose errors, and always calls `queryExecutionService.removeNode(nodeId)`. Full cleanup then calls `dropAllMaterializations()` after synchronous JS-side disposal.
- Risks: disposal detection is structural and shallow. Async cleanup ordering is documented but only JS disposal is guaranteed before table dropping.
- Study notes: table/materialization cleanup is delegated to the service, not the nodes.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/cleanup_manager_unittest.ts`
- Purpose: unit tests for `CleanupManager` disposal/error-handling behavior.
- Important symbols/configuration: mocked `QueryExecutionService`, lightweight `Trace`/`SqlModules`, and `createTestNode()` built from `TableSourceNode` with a forced `nodeId`.
- Dependencies/integration: tests only visible cleanup-manager contract, not deeper node behavior.
- Locked behaviors: dispose exceptions are swallowed, cleanup of empty/multiple node arrays is safe, `dropAllMaterializations()` runs during `cleanupAll`, and disposable nodes get `dispose()` called exactly once.
- Risks: mocked service only covers a subset of the real interface; tests do not assert `removeNode()` calls even though production code does that.
- Study notes: uses `Object.defineProperty` to override readonly `nodeId`, which signals test dependence on node identity rather than construction path.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_info.ts`
- Purpose: defines the canonical column metadata shape passed between nodes and utilities for deriving/normalizing it.
- Important symbols/configuration: `ColumnInfo`, `columnInfoFromSqlColumn`, `newColumnInfo`.
- Dependencies/integration: depends on `PerfettoSqlType` and `SqlColumn`; likely used broadly by source, join, modify, and chart nodes.
- Behavior: `columnInfoFromSqlColumn` copies SQL metadata into builder format; `newColumnInfo` resolves `alias ?? name` into the final visible name, clears `alias`, preserves type/description/checked, and carries `typeUserModified`.
- Risks: alias collapsing is destructive by design; downstream code must understand that once normalized, original source name is lost in `name`.
- Study notes: `typeUserModified` exists specifically to prevent upstream schema refreshes from clobbering user-edited types.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_info_unittest.ts`
- Purpose: unit tests for `column_info` normalization helpers.
- Important symbols/configuration: explicit `PerfettoSqlType` fixtures and checks against `PerfettoSqlTypes`.
- Locked behaviors: unchecked-by-default construction, alias-to-name promotion in `newColumnInfo`, optional checked override, alias clearing, and type preservation including timestamp types.
- Risks: assertions mix structural equality and reference identity expectations (`result.type === intType`), so implementation refactors that clone types may fail tests.
- Study notes: comments make the intended semantics explicit: child nodes should see aliased names as the new canonical names.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_selector.ts`
- Purpose: reusable checkbox-based column selection widget with optional drag reordering and optional extra per-row controls.
- Important symbols/configuration: `ColumnSelectorAttrs`, `ColumnSelector` component, `draggable`, `renderExtra`, `emptyState`.
- Dependencies/integration: uses `ColumnInfo`, `Button`, `Checkbox`, and `DraggableItem`; intended to replace duplicated column-selection UI across nodes like modify/union/join.
- Behavior: supports select-all/deselect-all, checkbox toggles, optional drag reorder via splice, and an empty-state override when no columns exist.
- Risks: component mutates via shallow copies only; consumers must treat returned arrays as source of truth. Drag reorder assumes stable index semantics.
- Study notes: layout/styling is intentionally tied to existing modify-columns CSS classes (`.pf-modify-columns-content`, `.pf-column-list`).

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/common.scss`
- Purpose: shared SCSS primitives for builder inputs, nodes, editors, round action buttons, and hotkey labels.
- Important symbols/configuration: `.pf-exp-input`, `.pf-exp-node`, `.pf-exp-editor`, `.pf-qb-round-action-button`, `.pf-exp-menu-label-with-hotkey`.
- Dependencies/integration: imports theme variables from `assets/theme`; reused widely across builder subcomponents.
- Risks: `.pf-exp-node` caps width at `300px`, which may constrain richer node UIs unless overridden. Shadow/spacing are centralized here, so visual changes propagate widely.
- Study notes: selected/dragging node styling is standardized here, not in graph-specific SCSS.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/core_nodes.ts`
- Purpose: registers the built-in Data Explorer node types and their factory/deserialization behavior in `nodeRegistry`.
- Important symbols/configuration: `registerCoreNodes`, many node registrations keyed by string id, default allowed-children list, and `applyJoinColumnDefaults` post-deserialization helper.
- Dependencies/integration: central integration point for node classes (`SlicesSourceNode`, `TableSourceNode`, `JoinNode`, `MetricsNode`, `VisualisationNode`, `GroupNode`, etc.), icons, `NodeType`, and registry lifecycle hooks (`preCreate`, `deserialize`, `postDeserializeLate`, `deserializeConnections`, `postDeserialize`).
- Behavior: source nodes, modification nodes, multisource nodes, export nodes, and groups each define creation defaults and restoration logic. Special cases include modal table preselection, timeline-derived time range initialization, join-column fixups after import, and group-node reconstruction from inner node ids/external connections.
- Risks: registry wiring is dense and highly stateful; factory defaults must stay aligned with node validation rules. Group deserialization and join post-fixups are particularly fragile because they depend on node graph order and downstream state.
- Study notes: this file is the clearest map of available builder node capabilities and which nodes can legally attach to others via `setDefaultAllowedChildren()`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list.scss`
- Purpose: styling for the SQL function selection/configuration UI.
- Important symbols/configuration: modal width (`600px`), scroll container, function card/header/module/signature/description classes, selected-function styling layer, and function argument/error styles.
- Dependencies/integration: meant to pair with `function_list.ts` and likely a function-selection modal/wizard elsewhere.
- Risks: some colors use `--surface-variant`/`--primary`/`--error` variables rather than the newer `--pf-color-*` naming, so theme consistency depends on both variable sets existing.
- Study notes: selected-card styling is layered under `@layer pf-widgets` to override generic card styles.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list.ts`
- Purpose: searchable, tag-filterable Mithril UI for browsing SQL functions from `SqlModules`.
- Important symbols/configuration: `FunctionWithModule`, `FunctionListAttrs`, `MatchType`, `SearchBar`, `FunctionCard`, and `FunctionList` with internal `selectedTags`.
- Dependencies/integration: uses `SqlModules`/`SqlModule`/`SqlFunction`, `FuzzyFinder`, `CardStack`, `Chip`, `EmptyState`, `markdown-it`, and CSS classes from the paired SCSS.
- Behavior: excludes private functions (`_` prefix), filters functions by ANDed module tags, searches in three passes (fuzzy name, exact description substring, exact argument-name substring), and marks the origin of non-name matches with chips.
- Risks: markdown descriptions are rendered via `m.trust(md.render(...))`; safety depends on source descriptions being trusted or markdown-it defaults being acceptable. Search precedence is name > description > arg name, so lower-priority matches are suppressed once a function matched earlier.
- Study notes: package/module display suppresses `prelude.*` namespace noise by hiding modules whose first include-key segment is `prelude`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list_unittest.ts`
- Purpose: logic-focused tests for function filtering/search concepts used by `FunctionList`.
- Important symbols/configuration: helpers to create mock `SqlFunction`, `SqlModule`, and `SqlModules`.
- Locked behaviors: private functions are excluded, name/description/argument-name searching finds expected matches, and tag filtering uses AND semantics.
- Risks: these are not component-render tests; they replicate simplified filtering logic rather than invoking `FunctionList` directly, so UI/search implementation can drift from tests.
- Study notes: mock modules use tags like `time`, `android`, `formatting`, showing intended tag taxonomy for module-level discovery.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/graph.scss`
- Purpose: minimal graph-surface styling for the node canvas area and its control overlay.
- Important symbols/configuration: `.pf-exp-node-graph`, nested `.pf-canvas`, and `.pf-exp-node-graph__controls`.
- Dependencies/integration: imports the global theme and expects a child canvas element that fills height.
- Behavior: graph area is full-height, relative-positioned, overflow-hidden, with absolute controls pinned top-left.
- Risks: styling is intentionally sparse; deeper graph visuals/layout must come from other graph/node SCSS files.
- Study notes: contrast with `builder.scss`: this file styles the inner graph container, while the outer layout and floating warnings/buttons are handled higher up.
