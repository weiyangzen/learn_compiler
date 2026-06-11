## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_node_unittest.ts`
- Purpose: executable contract for `MetricsNode` and `parseMetricBundleForValue`; it defines the expected lifecycle for metric-node validation, structured-query/spec generation, state migration, cloning, and proto result parsing.
- Important symbols: local helpers `makeState`, `makeValueCol`, `makeConnected`, `makeSpecNode`; test coverage for `getDimensions`, `validate`, `onPrevNodesUpdated`, `getStructuredQuery`, `getMetricTemplateSpec`, `deserializeState`, `clone`, `nodeDetails`, `nodeSpecificModify`; proto helper `buildTestProto`.
- Dependencies: `MetricsNode`/`parseMetricBundleForValue`, `NodeType`, query-builder test utilities, `isColumnDef`, and generated `protos.TraceMetricV2Spec`/`TraceSummary` types.
- Integration role: documents that `MetricsNode` sits on top of a prior query node, consumes numeric value columns plus non-value dimensions, emits both a structured query and a metric-template proto, and participates in trace-summary export/import flows.
- Risks/behavioral edges surfaced by tests: migration from multiple legacy serialized formats (`metricId`, `valueColumn`, `values[]`), pruning stale/non-numeric value columns on upstream schema changes, custom-unit enforcement for `CUSTOM`, and multi-value metric handling. Duplicate prefixes and cross-node summary concerns are not covered here; those are delegated to `TraceSummaryNode` tests.
- Study notes: the parser tests show one summary bundle can represent multiple value columns but `parseMetricBundleForValue` extracts one value index at a time, constructing a per-metric schema with text dimensions and one quantitative measure.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node.scss`
- Purpose: layout-only styling for modify-columns-adjacent UI, especially switch/if row composition and join-modal split-pane layout.
- Important selectors: `.pf-exp-switch-component`, `.pf-exp-if-component`, `.pf-exp-switch-case`, `.pf-exp-if-clause`, `.pf-join-modal-layout`, `.pf-join-modal-controls`, `.pf-join-modal-info`.
- Dependencies: CSS custom properties such as `--pf-color-border`; no TypeScript coupling is visible here.
- Integration role: gives the node editor predictable flexbox structure and a two-column modal with fixed controls width plus scrollable info panel.
- Risks: fixed widths/heights (`300px`, `400px`) may constrain long content or small viewports; this file does not contain responsive overrides.
- Study notes: comments indicate the form widgets themselves own spacing, so these classes intentionally provide only coarse structural layout.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node.ts`
- Purpose: query-builder node that selects, reorders, renames, and optionally re-types columns from its primary input.
- Important symbols: `ModifyColumnsNodeAttrs.selectedColumns`; `finalCols` applies `checked` filtering and alias projection; `onPrevNodesUpdated` refreshes from upstream while preserving `checked`, `alias`, and user-modified type; `validate` rejects missing input, duplicate output names, and empty selections; `nodeSpecificModify` renders `ColumnSelector`, alias `TextInput`, and `renderTypeSelector`; `getStructuredQuery` emits passthrough unless any deselection/alias exists.
- Dependencies: Mithril, `QueryNode`/`NodeContext`, `ColumnInfo`, `PerfettoSqlType`, `StructuredQueryBuilder`, `ColumnSelector`, node-detail/doc widgets, `renderTypeSelector`, and `NodeIssues`.
- Integration role: schema-shaping node between sources/operations and downstream consumers; its `finalCols` is the authoritative downstream schema, while `getStructuredQuery` only changes SQL when user-visible column modifications exist.
- Risks: `getStructuredQuery` ignores type overrides entirely, so type edits appear UI/schema-facing rather than SQL-facing; validation only checks duplicate trimmed aliases among checked columns, not SQL keyword conflicts; `onPrevNodesUpdated` matches old columns only by original `name`, so upstream renames effectively reset local customizations.
- Study notes: `finalCols` clears aliases in emitted schema after applying them to `name`, which is important for downstream nodes expecting finalized names instead of rename metadata.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_node_unittest.ts`
- Purpose: verifies `ModifyColumnsNode` state semantics, especially validation, serialization shape, `finalCols`, upstream refresh preservation, and clone correctness.
- Important symbols: helper `createModifyColumnsNodeWithInput`; tests for duplicate-name detection, alias handling, `typeUserModified` preservation, and clone deep-copy behavior.
- Dependencies: `ModifyColumnsNode`, query-node test helpers, and `PerfettoSqlTypes`.
- Integration role: locks in the intended contract that this node preserves user customizations across graph rewiring and does not rewrite internal column identity during cloning.
- Risks highlighted: graph rewrites are expected to preserve user-set types/aliases/checked state; regressions here would silently corrupt downstream schemas. Tests do not inspect emitted structured queries, so SQL-generation regressions could slip through.
- Study notes: several tests intentionally bypass `onPrevNodesUpdated` during connection to keep explicit test state, implying real graph wiring normally auto-populates `selectedColumns`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/modify_columns_utils.ts`
- Purpose: shared UI helper for selecting a column’s logical type, including simple scalar types, original ID type, and join-target types derived from loaded SQL modules.
- Important symbols: private `getTablesWithIdColumn(sqlModules)` scans tables for pure `id` columns whose source table matches the table definition; `renderTypeSelector` builds a `PopupMenu` of original ID type, `SIMPLE_TYPE_KINDS`, and `JOINID...` submenu entries.
- Dependencies: Mithril, `MenuItem`/`PopupMenu`, `PerfettoSqlType` utilities (`isIdType`, `typesEqual`, `perfettoSqlTypeToString`), `ColumnInfo`, and `SqlModules`.
- Integration role: used by `ModifyColumnsNode` to let users reinterpret column semantics for later UI/features that depend on type metadata.
- Risks: the helper snapshots `originalType` from `col.type`, so callers must pass the true original if they want restoration semantics; `JOINID` options depend entirely on `sqlModules` availability and current table metadata.
- Study notes: when no `sqlModules` are loaded, the submenu intentionally degrades to a disabled “Load a trace first” item rather than disappearing.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sort_node.ts`
- Purpose: node that orders rows by one or more upstream columns while preserving schema.
- Important symbols: `SortCriterion {colName, direction}`, `sortCols` resolves valid configured columns against current `sourceCols`, `nodeSpecificModify` combines a multiselect picker with draggable criteria ordering and direction toggles, `validate` requires an input plus at least one resolvable sort column, `getStructuredQuery` emits `withOrderBy` or passthrough.
- Dependencies: Mithril, `StructuredQueryBuilder`, node-issue helpers, `LabeledControl`/`OutlinedMultiSelect`/`DraggableItem`, `Button`, and node-doc/detail widgets.
- Integration role: pure relational operation layer; downstream schema is unchanged, but query semantics and result ordering are altered.
- Risks: stale `sortCriteria` entries remain in attrs if upstream columns disappear, though `sortCols` and validation ignore them; no deduplication beyond multiselect behavior is enforced at data level.
- Study notes: unlike some nodes, this one tolerates empty criteria at query-build time by returning a passthrough reference, preserving graph continuity even when the UI is not yet configured.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/slices_source.scss`
- Purpose: styling for the built-in slices source node label/details presentation.
- Important selectors: `.pf-slice-source-label` with compact font and aligned label span, `.pf-slice-source-details` for lighter secondary text.
- Dependencies: imports shared `../../common` SCSS tokens/mixins.
- Integration role: supports source-node presentation rather than query behavior.
- Risks: nested `span` sizing is fixed to `6.25rem`, which may truncate or misalign translated/long labels.
- Study notes: this file is small and narrowly scoped; the styling matches a compact source-node card pattern.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/slices_source.ts`
- Purpose: fixed source node for the `thread_or_process_slice` table/view with a curated column set and associated SQL type metadata.
- Important symbols: `SlicesSourceNode`, `slicesSourceNodeColumns(checked)`, `getStructuredQuery()` using `StructuredQueryBuilder.fromTable('thread_or_process_slice', 'slices.with_context', ...)`, and the explicit column catalog including `id`, `ts`, `dur`, process/thread identifiers, and `arg_set_id`.
- Dependencies: query-node interfaces, `columnInfoFromSqlColumn`/`newColumnInfo`, `StructuredQueryBuilder`, `SqlColumn`, and doc/detail widgets.
- Integration role: seed node for common slice analysis; exposes a stable schema without requiring runtime table lookup from `SqlModules`.
- Risks: the schema is hardcoded, so upstream stdlib/table changes must be manually mirrored here; validation is unconditional `true`, so mismatches against actual backend schema would surface only at execution time.
- Study notes: join-capable columns are annotated as `joinid`/`id`, which likely enables downstream type-aware UI such as join selectors or column type pickers.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/sql_source.ts`
- Purpose: freeform SQL source node with optional secondary query dependencies (`$input_N`) and manual/auto execution semantics.
- Important symbols: inner `SqlEditor` component; `stripCommentsAndStrings` and `validateStatementStructure` guard allowed SQL shape; `secondaryInputs` is unbounded and names ports `$input_0`, `$input_1`, ...; `onQueryExecuted` updates discovered columns and notifies downstream; `getStructuredQuery` packages SQL text, dependency queries, and last-known column names into `StructuredQueryBuilder.fromSql`; `findDependencies` regex-scans `$name` references.
- Dependencies: Mithril, `Editor`, `notifyNextNodes`, `StructuredQueryBuilder`, `setValidationError`, query-node types, and doc/detail widgets.
- Integration role: escape hatch source for custom SQL, plus composition point that can reference other graph nodes as SQL subqueries via dependency aliases.
- Risks: statement validation is syntactic and regex-based, so it is intentionally shallow; column discovery depends on last execution and is cleared on edits to avoid stale schemas; `findDependencies` detects all `$ident` tokens without SQL parsing, so false positives in unsupported contexts are possible.
- Study notes: this node forces `autoExecute` default to `false`, unlike many graph nodes, reflecting that query text changes should not run implicitly.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/sql_source_unittest.ts`
- Purpose: validates SQL source node initialization, dependency ordering, structured-query assembly, and statement-structure policy.
- Important symbols: coverage around `secondaryInputs.portNames`, `inputNodesList` sorting, dependency alias order, and many `validateStatementStructure` edge cases via `validate()`.
- Dependencies: `SqlSourceNode`, query-builder test helpers, and a mocked `Trace`.
- Integration role: codifies allowed SQL grammar: optional leading `INCLUDE PERFETTO MODULE` statements, followed by one final `SELECT`/`WITH` query, with nested selects/comments/strings tolerated inside that final statement.
- Risks highlighted: multiple top-level statements after the final query are disallowed; tests do not cover malformed quoted strings or exotic SQL dialect edge cases, so regex sanitization remains an approximation.
- Study notes: the dependency tests show alias order is semantically important and derived from port index, not connection order.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/table_source.scss`
- Purpose: styling for table source details and reusable table-description rendering.
- Important selectors: `.pf-stdlib-table-node .pf-details-box`, `.pf-exp-table-description table/th/td`.
- Dependencies: shared `../../common` and CSS variables like `--pf-color-border`.
- Integration role: supports both table-source informational panels and join-modal table description reuse.
- Risks: plain table styling only; no responsive/mobile adaptation is visible.
- Study notes: the nested `.pf-exp-table-description` comment explicitly says the style is shared outside the node itself.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/table_source.ts`
- Purpose: source node backed by a runtime-selected SQL table from `SqlModules`, plus modal-based table selection helper.
- Important symbols: `TableSourceNodeAttrs.sqlTable`, `modalForTableSelection(sqlModules)`, `TableSelectionResult`, `TableSourceNode.sqlTable` runtime resolution, `finalCols` from table columns, `validate` requiring a selected/resolvable table, `getStructuredQuery` using `fromTable(name, includeKey, columnNames, nodeId)`.
- Dependencies: Mithril, `SqlModules`/`SqlTable`, `showModal`/`closeModal`/`redrawModal`, `TableList`, `TableDescription`, `StructuredQueryBuilder`, node-issue/doc/detail helpers.
- Integration role: standard library table entrypoint for the query graph; bridges UI table browsing with serialized graph state via `attrs.sqlTable` string.
- Risks: runtime `sqlTable` is resolved once in the constructor, so if `sqlModules` changes later the node will not self-refresh; multi-select table modal returns multiple results, but this file only defines the helper, not the graph-side fan-out behavior.
- Study notes: ctrl/meta-click enables modal multi-select, otherwise single-click immediately resolves and closes.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source.scss`
- Purpose: styling for the time-range source editor and info display.
- Important selectors: `.pf-timerange-mode-row`, `.pf-timerange-list`, `.pf-timerange-info-mode`, `.pf-node-info-empty`, plus section-title/value-display styles.
- Dependencies: theme CSS vars, including fallbacks to app-color tokens.
- Integration role: makes dynamic/static mode controls and readouts visually distinct from generic node editors.
- Risks: several comments imply richer design intent than the TypeScript currently consumes; unused selectors may accumulate if UI structure changes.
- Study notes: the larger scaled switch in `.pf-timerange-mode-row` suggests this node emphasizes mode selection as the primary affordance.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source.ts`
- Purpose: source node that materializes a one-row time range, either static or dynamically synced to the current timeline selection.
- Important symbols: `TimeRangeSourceNodeAttrs {start,end,isDynamic}`, runtime `start/end` as `Time`, polling constant `SELECTION_POLL_INTERVAL_MS`, `validate`, `getStructuredQuery` via `StructuredQueryBuilder.fromTimeRange`, `toggleDynamicMode`, `updateFromSelection`, `dispose`.
- Dependencies: Mithril, time primitives (`Time`, `TimeSpan`), `PerfettoSqlTypes`, `Button`/`Switch`/`Anchor`/`Callout`, `InlineField`, `NodeIssues`, and doc/detail widgets.
- Integration role: converts timeline context into query-builder input, exposing `id/ts/dur` columns and optionally following live selection changes through polling.
- Risks: dynamic mode uses `window.setInterval` polling instead of subscription, so lifecycle cleanup is critical; validation is stricter than query generation because `getStructuredQuery` allows unset start/end to mean dynamic/full-trace bounds; manual numeric entry uses `BigInt` parsing but silently ignores invalid updates.
- Study notes: cloning always snapshots to static mode, which is a deliberate persistence/duplication choice rather than a faithful runtime-mode copy.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source_unittest.ts`
- Purpose: regression coverage for static/dynamic time-range behavior, serialization, query generation, and interval cleanup.
- Important symbols: `createMockTrace`, `makeNode`, fake-timer tests around `dispose` and dynamic polling.
- Dependencies: `TimeRangeSourceNode`, `Trace`, `Time`/`TimeSpan`, and test utilities.
- Integration role: fixes the semantic split between stored attrs and runtime values, especially for dynamic nodes whose persisted attrs intentionally omit `start/end`.
- Risks highlighted: disposal bugs would leak polling intervals; dynamic mode immediately overwrites constructor-provided timestamps with current selection/full trace.
- Study notes: tests assert `getStructuredQuery()` can still return a valid “dynamic” query for missing static bounds, even when `validate()` would fail for static editing state.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_node.ts`
- Purpose: terminal aggregation node that collects multiple `MetricsNode` inputs into a `TraceSummarySpec`, renders configuration details, and exports a self-contained textproto spec.
- Important symbols: `secondaryInputs` with min 1/unbounded max; `getAllMetricsNodes()` sorted by port index; `validate()` enforcing input type, non-empty metrics set, unique metric ID prefixes, and per-metric validity; `nodeSpecificModify()` accordion summary plus Export button; `showExportModal()` embedding query trees with `getStructuredQueries`/`buildEmbeddedQueryTree`; `getTraceSummarySpec()`.
- Dependencies: Mithril, generated `protos`, `MetricsNode`, `TraceSummaryResultsPanel`, `Accordion`, modal/code-snippet widgets, enum-label helpers, proto text conversion, and node-detail/doc widgets.
- Integration role: boundary between graph-authored metric templates and Perfetto trace-summary execution/export; it does not itself produce a structured SQL query.
- Risks: query embedding mutates `templateSpec.query` before export; uniqueness is enforced only on non-empty prefixes, so unnamed metrics can coexist but may be harder to distinguish; `getStructuredQuery()` being `undefined` means any generic pipeline expecting every node to emit SQL must special-case this node.
- Study notes: port order is meaningful and preserved into the final summary spec.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_node_unittest.ts`
- Purpose: validates `TraceSummaryNode` type/shape, input constraints, summary-spec assembly, and serialization triviality.
- Important symbols: `makeMetricsNode`, `makeConnectedMetricsNode`, tests for unique IDs, empty `finalCols`, input-type validation, multi-input bundling, and port-order preservation.
- Dependencies: `TraceSummaryNode`, `MetricsNode`, `NodeType`, and graph test helpers.
- Integration role: codifies that `TraceSummaryNode` is a non-SQL endpoint consuming only metrics nodes and translating them into ordered `metricTemplateSpec` entries.
- Risks highlighted: invalid child metrics cause parent validation failure, but tests do not inspect export modal behavior or embedded query-tree generation.
- Study notes: serialized state is intentionally `{}`, so all meaningful behavior lives in graph topology plus child-node attrs.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_results_panel.ts`
- Purpose: Mithril results panel that executes trace-summary specs against the trace engine, parses proto bundles, and renders results in one or more `DataGrid` tabs.
- Important symbols: parsing helpers `parseDimensionValue`, `parseValueNumber`, `extractDimensionNames`, `parseTraceSummaryProto`; execution-state union `idle/loading/error/done`; `computeSpecHash`; menu rendering with manual/auto execute; `execute()` calling `engine.summarizeTrace([summarySpec], ..., 'proto')`.
- Dependencies: Mithril, `protos`, `TraceSummaryNode`, `Trace`, `DetailsShell`, `Button`, `Spinner`, `Switch`, `Tabs`, `DataGrid`, query-tree embedding helpers, and result empty-state widgets.
- Integration role: runtime bridge from query-builder metric templates to rendered tabular results. It re-embeds upstream query trees per metric before execution, then splits each bundle into per-value-column tabs.
- Risks: `computeSpecHash` ignores some possible template fields such as dimension display metadata, so auto-execute invalidation may miss certain config changes; `parseValueNumber` only handles `doubleValue`, treating absent/non-double values as `null`; there is no cancellation path for long-running executions.
- Study notes: result tab identity comes from metric IDs derived from proto specs, and a bundle without specs falls back to `bundleId`/`unknown` conventions.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/union_node.ts`
- Purpose: multi-input node that intersects schemas across inputs and emits a `UNION ALL` over selected common columns.
- Important symbols: `UnionNodeAttrs.selectedColumns`, `secondaryInputs` min 2/unbounded, `inputNodesList` sorted by port, `getCommonColumns()`, `onPrevNodesUpdated()` preserving checked state, `validate()` for disconnected/insufficient inputs and common-schema presence, `getStructuredQuery()` wrapping each input with `withSelectColumns` before `withUnion(..., true, nodeId)`.
- Dependencies: Mithril, `notifyNextNodes`, `ColumnInfo` helpers, `NodeIssues`, `StructuredQueryBuilder`, `ColumnSelector`, `Callout`, and doc/detail widgets.
- Integration role: schema-alignment operator for stacking rows from heterogenous-but-overlapping sources; also overrides `context.onchange` to notify downstream nodes when its own configuration changes.
- Risks: common-column matching is by name only, not type compatibility; this can produce unions across semantically incompatible columns if names collide. The constructor rewrites `context.onchange`, so shared-context assumptions could be subtle if reused elsewhere.
- Study notes: unlike SQL `UNION`, this always chooses `UNION ALL` (`useUnionAll = true`), so deduplication is intentionally not performed.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/union_node_unittest.ts`
- Purpose: verifies schema intersection, validation, cloning, and union query generation behavior.
- Important symbols: direct tests of private `getCommonColumns()`, preservation of checked flags through `onPrevNodesUpdated()`, and structural assertions on `experimentalUnion`.
- Dependencies: `UnionNode`, `QueryNode`, and structured-query test helpers.
- Integration role: defines user-visible semantics for disconnected secondary inputs, minimum arity, and checked-column projection.
- Risks highlighted: tests confirm name-only schema intersection but do not cover type mismatches, alias interactions, or runtime execution of the unioned query.
- Study notes: clone tests explicitly note that graph topology is not copied, only node-local `selectedColumns` state.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/visualisation_node.ts`
- Purpose: non-schema-changing visualization/filter node that manages multiple chart configs and shared chart-derived filters, and can emit a filtered structured query for downstream nodes.
- Important symbols: `ChartType`, `BarOrientation`, `ChartConfig`, `generateChartId`, `getDefaultChartLabel`, `VisualisationNodeAttrs {chartConfigs, chartFilters}`; methods for chart CRUD/reordering, filter CRUD, `getChartableColumns`, `nodeDetails`, `nodeSpecificModify`, and `getStructuredQuery` via `createAutoGroupedFiltersProto` + `StructuredQueryBuilder.withFilter`.
- Dependencies: Mithril, `isQuantitativeType`, `SqlValue`, chart/filter helpers from `operations/filter`, UI widgets (`Chip`, `Button`, `Icon`, `Card`, `Popup`), chart picker grid, `NodeIssues`, and query-node/doc/detail helpers.
- Integration role: hybrid UI/query node. Upstream data is visualized in charts; user interactions add filters that modify the downstream query while leaving the output schema intact.
- Risks: validation only checks input presence and source columns, not per-chart config correctness; several methods mutate arrays in place, so external consumers depend on Mithril redraw/onchange timing; filter migration parses string values heuristically, which may reinterpret serialized strings into numbers.
- Study notes: comments document a current single-measure limitation and sketch a planned multi-measure design, making this file a useful roadmap for future chart capability expansion.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/aggregations.scss`
- Purpose: styling for aggregation editor/list UI.
- Important selectors: `.pf-exp-multi-select-container`, `.pf-exp-aggregations-list`, `.pf-exp-aggregation-viewer`, `.pf-exp-aggregation-editor`.
- Dependencies: shared `../common` SCSS, including `$border-radius-large` and `.pf-exp-editor`.
- Integration role: presentation layer for aggregation operations/configuration elsewhere in the query builder.
- Risks: none visible beyond typical fixed-spacing concerns; logic is entirely in the consuming TS code, which is not shown here.
- Study notes: viewer uses monospace and hover styling, implying aggregation expressions are shown as code-like snippets.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter.scss`
- Purpose: comprehensive styling for filter chips, grouped AND/OR layouts, filter summaries, SQL-expression editor container, and filter-node control layout.
- Important selectors: `.pf-filter-chip-wrapper`, `.pf-filter-operator-badge`, `.pf-filter-group`, `.pf-or-group-container`, `.pf-filter-summary`, `.pf-filter-input-options`, `.pf-filters-list`, `.pf-filter-sql-editor`.
- Dependencies: shared `../common` SCSS, app theme vars, and helper functions like `color-mix`.
- Integration role: supports both compact node-details summaries and richer filter-editing UI with grouped logic and enabled/disabled states.
- Risks: many specialized variants increase coupling to exact DOM class structure; large max-width constraints (`250px`, `280px`) may affect long values or narrow layouts.
- Study notes: the styles distinguish grouped logical structure visually (`AND` connectors, `OR` box treatment), which matches the filter logic helpers imported by `VisualisationNode`.
