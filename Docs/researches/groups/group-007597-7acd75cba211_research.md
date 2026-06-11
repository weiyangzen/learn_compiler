## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter.ts`
- Purpose: defines the query-builder filter model (`UIFilter`), text/display parsing/formatting helpers, protobuf conversion, auto-grouping rules, and Mithril UI for filter chips/summary.
- Important symbols: `UIFilter` union; `formatFilterValue`; `normalizeDataGridFilter`; `isFilterDefinitionValid`; `parseFilterFromText`; `ALL_FILTER_OPS`; `createFiltersProto`; `createExperimentalFiltersProto`; `createAutoGroupedFiltersProto`; `formatFilterDetails`; `formatFilterSummary`.
- Dependencies: Mithril, `Chip`, `Intent`, `SqlValue`, `ColumnInfo`, datagrid `Filter`, `protos.PerfettoSqlStructuredQuery`, `ColumnName`.
- Integration role: bridges datagrid filters and structured-query filters, including conversion from UI objects into protobuf filter/group messages and rendering filter state back into node details.
- Risks: `normalizeDataGridFilter()` maps `'not glob'` to `'glob'` and explicitly loses negation; `parseFilterValue()` only parses a single scalar despite comments mentioning comma-separated arrays; protobuf generation rejects mixed-type `IN` arrays; bigint values are coerced to `number`, which can lose precision for large int64s.
- Study notes: equality filters on the same column are OR-grouped by `createAutoGroupedFiltersProto()`, while non-equality filters are AND-grouped; disabled filters are dropped at proto-generation time; filter toggling/removal in `formatFilterDetails()` is stateful and relies on object identity.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter_unittest.ts`
- Purpose: unit-tests filter protobuf generation and grouping behavior.
- Important symbols/configuration: local `createFilter()` helper; fixtures for `sourceCols`; tests for `createFiltersProto`, `createExperimentalFiltersProto`, and `createAutoGroupedFiltersProto`.
- Dependencies: Vitest/Jest-style `describe`/`it`/`expect`, filter module exports, `ColumnInfo`, protobuf enums.
- Integration role: locks in the current semantics for disabled-filter dropping, string vs int proto RHS selection, default experimental group operator, and auto-grouping by column/op family.
- Risks/gaps: no coverage for parsing/formatting helpers, `not glob`, `in`/`not in` normalization, mixed-type array rejection, bigint handling, or interactive chip rendering.
- Study notes: tests assume int columns map to `int64Rhs`, string columns to `stringRhs`, and that multi-column auto-grouping emits nested `groups` rather than flat `filters`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/operation_component.scss`
- Purpose: shared layout styling for query-builder operation editors.
- Important symbols/configuration: imports `common`, `filter.scss`, `aggregations.scss`; styles `.pf-exp-query-operations`, `.pf-exp-editor`, `.pf-select`, `.pf-text-input`, `.pf-exp-delete-button`.
- Dependencies: upstream SCSS partials and CSS variables such as `--pf-color-text-muted` / `--pf-color-danger`.
- Integration role: provides consistent flex layout, spacing, and delete-button hover treatment across operation editor widgets.
- Risks: very small file, but it assumes imported partials define compatible class names and variables.
- Study notes: editors are horizontally arranged with flexible inputs and a danger-colored delete affordance on hover.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_builder_utils.ts`
- Purpose: utility layer for error/warning derivation, structured-query graph extraction, query hashing, and conversion from flat query lists to embedded trees.
- Important symbols: `findErrors`; `findWarnings`; `getStructuredQueries`; `queryToRun`; `hashNodeQuery`; `isAQuery`; `buildEmbeddedQueryTree`; `inlineQueryRefs`; `inlineMultiInputRefs`.
- Dependencies: `protos`, `QueryResponse`, bigint-safe JSON stringify helper, `Query`/`QueryNode`, `SqlSourceNode`.
- Integration role: centralizes validation/error UX, produces dependency-ordered structured queries for execution, and prepares fully embedded trees for APIs that cannot resolve shared-query IDs externally.
- Risks: `inlineMultiInputRefs()` is a manual whitelist that must be updated whenever new multi-input proto fields are added; cycle handling returns early and leaves already-visited refs as-is rather than throwing; `getStructuredQueries()` depends on `validate()` and `getStructuredQuery()` side effects being stable.
- Study notes: `findWarnings()` enforces a strict SQL-source rule that only `INCLUDE PERFETTO MODULE ...;` may precede the final statement; `hashNodeQuery()` uses full proto JSON as a deterministic change fingerprint.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_builder_utils_unittest.ts`
- Purpose: tests query-builder utility behavior around errors, warnings, query detection, and hashing.
- Important symbols/configuration: `createMockNode`, `createMockQueryResponse`, direct construction of `SqlSourceNode`, `Trace` stubs, protobuf-based hash fixtures.
- Dependencies: utility exports, `Query`/`QueryNode`/`NodeType`, `QueryResponse`, `SqlSourceNode`, `Trace`, protobufs.
- Integration role: verifies warning precedence, SQL-source warning rules, `isAQuery()` type guard behavior, and hash stability/change sensitivity.
- Risks/gaps: no tests for `getStructuredQueries()` DFS ordering or `buildEmbeddedQueryTree()` / `inlineMultiInputRefs()`, which are some of the more structurally sensitive utilities.
- Study notes: tests distinguish validation/query errors from warnings, and confirm `hashNodeQuery()` changes when table names, select columns, limits, or nested query shape changes.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_execution_service.ts`
- Purpose: serializes Data Explorer query execution, manages TP summarizer lifecycle/sync, tracks node staleness, and supports manual-execution UX.
- Important symbols: `QueryExecutionService`; `executeWithCoordination`; `processNode`; `syncWithTP`; `buildAllStructuredQueries`; `isNodeStale`; `handleManualNodeQueryChange`; `resetNode`; `removeNode`; `dropAllMaterializations`.
- Dependencies: `uuidv4Sql`, protobuf `TraceSummarySpec`, `Engine`, `Query`, `QueryNode`.
- Integration role: this is the execution coordinator between query-builder nodes and the trace processor summarizer API, including lazy materialization lookup, “Run Query” semantics, queueing, and stale/fresh state propagation back to UI.
- Risks: service state is global to the graph (`allNodes`, `summarizerId`, stale maps) and assumes a single serialized execution stream; `clearPendingExecution()` cancels queued work but not the currently running operation; `dropAllMaterializations()` does not clear local staleness/initialization caches; error handling assumes engine responses follow the documented `error/exists/tableName/sql` contract.
- Study notes: `autoExecute=false` has a distinct skip path after first sync; `justExecutedNodes` grants exactly one post-execution “column discovery” change that does not mark a node stale; TP is treated as the source of truth for materialization existence.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_execution_service_unittest.ts`
- Purpose: validates queue semantics, error propagation, cancellation, stale-slot behavior, and manual-node skip-path logic for `QueryExecutionService`.
- Important symbols/configuration: mocked `Engine`, `createTestNode()` using `TableSourceNode`, `mockSuccessfulExecution`, `mockInitialLoad`, `mockFreshNode`.
- Dependencies: `QueryExecutionService`, `QueryNode`, `TableSourceNode`, `Trace`, `SqlModules`, `Engine`, `Mocked` from Vitest.
- Integration role: codifies the concurrency contract of the execution queue and the subtle state machine around `initializedNodes` and `justExecutedNodes`.
- Risks/gaps: limited coverage of engine failure modes during summarizer creation/spec update, no tests for `getTableName()`, `removeNode()`, `dropAllMaterializations()`, or all-node sync behavior across larger graphs.
- Study notes: tests explicitly document the intended “one column discovery slot per execution” rule and FIFO/non-concurrent execution guarantees.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/results_panel.scss`
- Purpose: styling for result-panel empty/error/loading states, query stats, and failing-SQL display.
- Important symbols/configuration: `.pf-results-panel-empty-state`, `.pf-query-stats`, `.pf-failing-sql` and nested BEM elements, warning-state modifier.
- Dependencies: CSS variables for text, border, surface, and warning colors; spinner and button class names from shared widgets.
- Integration role: gives the results panel a consistent centered empty state and a readable SQL error block with copy affordance support.
- Risks: none in logic; UX depends on shared variable definitions and widget class names remaining stable.
- Study notes: the empty state uses pseudo-elements to vertically center content when small while still allowing scrolling when content grows.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/results_panel.ts`
- Purpose: renders query execution state, result tables/charts, filter-add hooks, export actions, and per-column cell rendering for the query builder.
- Important symbols: `ResultsPanel`; `ResultsPanelAttrs`; `getColumnType`; `createTimestampCellRenderer`; `createDurationCellRenderer`; `createIdCellRenderer`; `NAVIGABLE_TABLES`; `renderMenu`; `renderContent`.
- Dependencies: Mithril, `QueryResponse`, `DataGrid` and schema types, buttons/spinner/switch/menu widgets, `Query`/`QueryNode`, `FilterNode`, `VisualisationNode`, `ChartView`, `findErrors`, `normalizeDataGridFilter`, trace/time widgets, `SqlModules`, `QueryExecutionService`, Perfetto SQL type helpers.
- Integration role: this is the main result-view adapter between query execution state and UI, including grid schema construction from `finalCols`, timeline navigation from ID cells, join-column expansion menus, and forwarding DataGrid filter gestures back into query-builder filters.
- Risks: legacy filter-add path mutates `FilterNode` attrs via a cast; `normalizeDataGridFilter()` inherits the `'not glob'` semantics loss; join-column add-menu disable logic only checks raw existing column names, so same-name columns from distinct joins may be blocked; clipboard APIs assume browser availability.
- Study notes: `response + dataSource + validate()` is enough to show results even if `query` is absent; `VisualisationNode` bypasses the grid entirely; stale/manual execution state controls whether the panel shows data, spinner, or a prominent “Run Query” button.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/structured_query_builder.ts`
- Purpose: central factory for constructing `PerfettoSqlStructuredQuery` protobufs for the query-builder graph.
- Important symbols: `StructuredQueryBuilder`; `QuerySource`; `extractQuery`; `extractQueryId`; builder methods like `passthrough`, `withOrderBy`, `withLimitOffset`, `withGroupBy`, `withJoin`, `withUnion`, `withAddColumnsAndExpressions`, `withFilter`, `withFilterToIntervals`, `withFilterIn`, `fromTable`, `fromSql`, `fromTimeRange`.
- Dependencies: protobuf definitions and `nextNodeId`/`QueryNode`.
- Integration role: encapsulates the repository’s reference-vs-embedding strategy so nodes can produce compatible structured queries without manually manipulating proto internals.
- Risks: many builders convert bigint/int64 values to JS `number` (`fromTimeRange`, interval filters), risking precision loss; enum lookup by string in `withGroupBy`/`withJoin` can silently yield invalid values if callers pass unexpected op strings; `withAddColumns` assumes equality-join conditions and uses non-null assertions; multi-input proto fields depend on manually created wrapper refs.
- Study notes: single-input operations usually use `innerQueryId` references; multi-input operations create reference subqueries and embed them where the proto requires full messages; `createDurFilteredRef()` injects `dur >= 0` automatically for interval-based operators.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/structured_query_builder_unittest.ts`
- Purpose: tests `applyNodeColumnSelection()` behavior.
- Important symbols/configuration: mock `QueryNode` factory with `finalCols`, `createEmptyQuery()`, simple `PerfettoSqlType` fixtures.
- Dependencies: protobufs, `StructuredQueryBuilder`, `QueryNode`/`NodeType`, `ColumnInfo`, `PerfettoSqlType`.
- Integration role: pins the column-selection rule used by nodes that derive explicit select lists from `finalCols`.
- Risks/gaps: only a narrow slice of `StructuredQueryBuilder` is covered; none of the join/union/filter/time-range builders are exercised here.
- Study notes: the tests confirm that “all checked” means no explicit `selectColumns`, while unchecked columns or aliases cause explicit selection entries.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/table_list.scss`
- Purpose: styles the table-selection modal, search/filter controls, table cards, selected/disabled states, and rendered descriptions.
- Important symbols/configuration: `.pf-table-selection-modal`, `.pf-exp-node-panel-help`, `.pf-tag-filter`, `.pf-search-and-filter`, `.pf-selected-table`, `.pf-disabled-module`, `.table-description`.
- Dependencies: shared card/widget layers, CSS variables such as `--surface`, `--primary`, `--rgb-error`, and browser support for `:has()` and `@layer`.
- Integration role: provides the visual structure for the searchable SQL table picker and its filter chips/switches.
- Risks: `:has()` can be a browser-compatibility dependency; description styling assumes markdown-rendered HTML structure.
- Study notes: selected cards are accent-highlighted via `@layer pf-widgets` overrides; disabled modules are visually dimmed rather than removed unless the TS component filters them out.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/table_list.ts`
- Purpose: implements searchable/filterable table browsing and card rendering for SQL modules/tables.
- Important symbols: `TableList`; `TableCard`; `SearchBar`; `TableListAttrs`; `TableWithModule`; `MatchType`; `isTimestampedTable`; `getImportanceLabel`; `searchTables`.
- Dependencies: Mithril, `FuzzyFinder`, `SqlModules`/`SqlTable` helpers, card/empty-state/chip/switch/icon/tooltip widgets, `classNames`, `Intent`, `markdown-it`.
- Integration role: serves as the table-source discovery UI for the query builder, including tag filtering, hide-disabled/timestamp-only toggles, fuzzy name search, and description rendering.
- Risks: descriptions are rendered through `markdown-it` then injected with `m.trust`, so safety depends on the provenance/sanitization of table metadata; disabled-tag computation uses `allModules` and may diverge from the visible filtered set; search is fuzzy only for table names and plain substring matching elsewhere.
- Study notes: result ranking is by match source first (table name, then column name, then descriptions) and by table importance within each group; `prelude` module labels are hidden in the card body; selected tables are tracked externally via `selectedTables`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/testing/test_utils.ts`
- Purpose: shared factories/assertion helpers for Data Explorer query-builder tests.
- Important symbols: `createMockNode`; `createMockSourceNode`; `createMockIntervalNode`; `createColumnInfo`; `createColumnInfoWithType`; `STANDARD_TABLE_COLUMNS`; `INTERVAL_COLUMNS`; `SLICE_COLUMNS`; `connectNodes`; `connectSecondary`; `initializeNodeChain`; `expectColumnNames`; `expectValidationError`; `createNodeIssues`; `createMockStructuredQuery`.
- Dependencies: `QueryNode`/`NodeType`/`SecondaryInputSpec`, `ColumnInfo`, `NodeDetailsAttrs`, `NodeIssues`, protobufs, Perfetto SQL type definitions.
- Integration role: reduces duplication in node/unit tests by standardizing mock node construction, graph wiring, common schema fixtures, and issue assertions.
- Risks: mock nodes are intentionally shallow and may not reflect production node side effects; `clone()` reuses the original options snapshot rather than live node mutations; `createColumnInfo()` only handles simple kinds, so richer type cases must use `createColumnInfoWithType()`.
- Study notes: helpers are organized by concern and make the intended test patterns explicit, especially around node graph wiring and validation issue inspection.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/utils.ts`
- Purpose: lightweight query-builder type utilities for aggregation validation and common-column discovery.
- Important symbols: `isNumericType`; `isStringType`; `isColumnValidForAggregation`; `getAggregationTypeRequirements`; `getCommonColumns`; re-exported `typesEqual`.
- Dependencies: `PerfettoSqlType` helpers `isQuantitativeType`/`typesEqual`, `ColumnInfo`.
- Integration role: supports form validation and schema comparisons in query-builder nodes that need to reason about allowed operations or shared columns.
- Risks: `getCommonColumns()` intersects only by column name and excluded type filters, not by full type equality across inputs despite importing `typesEqual`; aggregation rules intentionally allow `SUM`/`MIN`/`MAX` on all types, which may be looser than backend semantics.
- Study notes: numeric types include IDs, join IDs, timestamps, durations, booleans, and arg-set IDs because they delegate to `isQuantitativeType()`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/utils_unittest.ts`
- Purpose: tests aggregation/type helper behavior.
- Important symbols/configuration: uses `PerfettoSqlTypes` fixtures and ad hoc ID/JOINID type objects; covers `isNumericType`, `isStringType`, `isColumnValidForAggregation`, `getAggregationTypeRequirements`.
- Dependencies: utility exports and Perfetto SQL type definitions.
- Integration role: captures the current type-policy contract used by aggregation UIs.
- Risks/gaps: no coverage for `getCommonColumns()` or the `typesEqual` re-export, so column-intersection behavior is currently unpinned by tests.
- Study notes: tests document that numeric-only aggregate ops are `MEAN`/`MEDIAN`/`PERCENTILE`/`DURATION_WEIGHTED_MEAN`, while `GLOB` is string-only and `COUNT(*)` requires no specific column.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/widgets.scss`
- Purpose: large shared stylesheet for query-builder widgets, forms, drag/drop lists, inline fields, metrics-export UI, and trace-summary presentation.
- Important symbols/configuration: imports `common` and `node_styling_widgets`; defines many reusable classes including `.pf-exp-list-item`, `.pf-exp-action-buttons`, `.pf-exp-form-list-item`, `.pf-outlined-field`, `.pf-outlined-multiselect`, `.pf-inline-field`, metrics modal/layout classes, and trace-summary detail classes.
- Dependencies: shared CSS variables, imported selectors, widget class names, and browser support for container queries, `color-mix`, and `@extend`.
- Integration role: acts as the main visual vocabulary for the query builder’s custom controls and specialized modal/layout components beyond node-specific styles.
- Risks: broad styling surface means imported selector or variable changes can have wide ripple effects; advanced CSS features (`@container`, `color-mix`) are compatibility dependencies.
- Study notes: the file is organized by widget families, with strong emphasis on responsive form layouts, accessible focus states, and grid/flex scaffolding for metrics-related modals and drag/drop editors.
