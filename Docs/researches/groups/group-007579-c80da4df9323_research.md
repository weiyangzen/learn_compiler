## `sources/perfetto/ui/src/components/widgets/datagrid/in_memory_data_source.ts`
- Purpose: `InMemoryDataSource` implements `DataSource` over preloaded `Row[]`, supporting flat-mode filtering, projection-to-aliases, sorting, distinct-value lookup, parameter-key discovery, and export without SQL execution.
- Key symbols: `useRows()` caches by columns/filters/sort; `applyFilters()` supports scalar ops, `glob`, `in`, null checks; `applySorting()` handles `number`, `bigint`, `string`, `Uint8Array`; helpers `valuesEqual()` and `compareNumeric()` define equality/ordering semantics.
- Integration: mirrors SQL datasource behavior by projecting `field -> alias`, uses `QueryResult`/`DataSourceRows` shapes, and depends on shared datagrid model types plus `stringifyJsonWithBigints` for filter cache comparison.
- Risks / study notes: `aggregateSummariesCache` is cleared/read but never populated here, so summaries appear effectively unimplemented; bigint comparisons convert differences to `Number`, which can overflow/lose precision; glob conversion is simplistic and may mishandle regex metacharacters beyond `*`, `?`, `[!]`.

## `sources/perfetto/ui/src/components/widgets/datagrid/in_memory_data_source_unittest.ts`
- Purpose: validates flat in-memory datagrid behavior across initialization, filtering, sorting, combined operations, cache reuse, and empty datasets.
- Key symbols: `sampleData` mixes `number`, `bigint`, `null`, and `Uint8Array`; `makeModel()` produces `FlatModel`; tests assert ordering, row counts, and cache identity (`result1.rows === result2.rows`) for unchanged inputs.
- Integration: acts as executable spec for `InMemoryDataSource` semantics, especially null ordering, stable sort expectations, and alias-preserving default columns.
- Risks / study notes: there is no test for aggregate summaries, `useDistinctValues()`, or `useParameterKeys()`, which matches the apparent summary gap in implementation; stable-sort expectations rely on JS engine sort stability.

## `sources/perfetto/ui/src/components/widgets/datagrid/model.ts`
- Purpose: defines datagrid model types for columns, filters, aggregates, pivot grouping, and id-based tree expansion state.
- Key symbols: `AggregateFunction`, `Filter` union (`OpFilter`, `InFilter`, `NullFilter`), `Pivot` with `expandedGroups`/`collapsedGroups`, and `IdBasedTree` with `expandedIds`/`collapsedIds`.
- Integration: this is the contract consumed by SQL and in-memory datasources; comments document semantic precedence rules for expansion denylist vs allowlist and pivot/tree mutual exclusivity.
- Risks / study notes: `Model` is lower-level than datasource-specific models and depends on callers to respect invariants like “pivot and tree are mutually exclusive”; aggregate naming is mid-transition (`aggregate` comment says “Rename to summary”).

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source.ts`
- Purpose: top-level SQL-backed `DataSource` wrapper that dispatches to flat, pivot, or tree engines and centralizes preamble execution plus distinct/parameter-key queries.
- Key symbols: `DatagridEngineSQLConfig`, `SQLDataSource`, `usePreamble()`, `distinctValuesSlot`, `parameterKeysSlot`, and engine-specific members `flatEngine`, `pivotEngine`, `treeEngine`.
- Integration: depends on `Engine`, `QuerySlot`, `SerialTaskQueue`, `SQLSchemaResolver`, and schema metadata; `useRows()` blocks downstream queries until optional preamble completes.
- Risks / study notes: `useDistinctValues()` orders by raw SQL `ORDER BY 1`, so semantics differ from in-memory sort rules; resolver fallbacks to raw column names can be useful but also make bad schema definitions harder to detect early.

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/flat.ts`
- Purpose: implements flat SQL datagrid queries, row counting, pagination, sorting, export, and aggregate summary queries.
- Key symbols: `SQLDataSourceFlat`, `getRows()`, `getSummaries()`, `buildQuery()`, and helpers `buildSelectClause`, `addFromClause`, `addFilterClause`, `addOrderByClause`, `addPaginationClause`.
- Integration: uses `SQLSchemaResolver` for joins/path resolution, `filterToSql()` for WHERE generation, `toAlias()` for safe display aliases, and `runQueryForQueryTable()` to materialize rows.
- Risks / study notes: `ORDER BY ${sort.alias}` relies on selected aliases being valid in SQL output; filters are serialized using their SQL string form, which is practical for cache keys but ties cache identity to SQL rendering details.

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/group_by.ts`
- Purpose: flat pivot/group-by datasource that issues ordinary `GROUP BY` SQL instead of hierarchical tree traversal.
- Key symbols: `SQLDataSourceGroupBy`, `buildGroupByQuery()`, `buildSummariesQuery()`, and exported `serializeFilters()`.
- Integration: consumes `PivotModel` and shared SQL helpers, producing row counts, grouped rows, summary rows, and exports for flat pivot display.
- Risks / study notes: sort always uses `COLLATE NOCASE`, which is helpful for strings but may be odd for numeric aggregate aliases; `GROUP BY` expressions are resolver output or raw fields, so schema drift can surface as SQL-time errors.

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/pivot.ts`
- Purpose: thin strategy wrapper selecting between flat group-by and hierarchical rollup-tree pivot implementations.
- Key symbols: `SQLDataSourcePivot`, `flat`, `tree`, `groupDisplay === 'flat'`.
- Integration: called by `SQLDataSource`; summaries follow tree or flat implementation depending on display mode, while `exportData()` always delegates to flat export.
- Risks / study notes: exporting ignores tree expansion/collapse state by design because it always uses flat grouped data; callers need to understand that tree display is a presentation mode, not a distinct export format.

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/rollup_tree.ts`
- Purpose: builds and queries a materialized SQL rollup table for hierarchical pivot/tree display using UNION ALL rollups plus recursive traversal.
- Key symbols: `SQLDataSourceRollupTree`, `useRollupTable()`, `createRollupTable()`, `buildTreeQuery()`, `buildPathCondition()`, and `sqlLiteral()`.
- Integration: depends on `createPerfettoTable`, `SQLSchemaResolver`, shared filter/aggregate helpers, and `GroupPath` expansion state from datagrid model.
- Risks / study notes: SQL is assembled by string concatenation, so correctness depends on `sqlLiteral()`/`toAlias()` escaping; rollup tables are rebuilt from source query/grouping/aggregate config and may be expensive on large inputs; path matching is value-based and carefully handles null/blob cases, which is a key semantic difference from ID-tree mode.

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/tree.ts`
- Purpose: implements id/parent-id tree datagrid mode by materializing a base table with child-count metadata, then traversing it recursively with expansion state.
- Key symbols: `SQLDataSourceTree`, `useTreeTable()`, `createTreeTable()`, `buildTreeQuery()`, and `buildExpansionExpr()`.
- Integration: consumes `TreeModel`, uses `SQLSchemaResolver` for column/join/filter resolution, and relies on `createPerfettoTable` plus recursive CTE ordering by sibling-local ranks.
- Risks / study notes: tree summaries are intentionally unsupported; expansion state is serialized from `ReadonlySet<bigint>` for cache keys; sorting is applied within siblings only, then preserved hierarchically via generated `__sort_path`.

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_schema.ts`
- Purpose: schema/resolver layer translating logical column paths into SQL expressions and JOIN plans for datagrid SQL generation.
- Key symbols: `SQLSchemaRegistry`, `SQLTableSchema`, `SQLColumnDef`, `SQLJoinDef`, `SQLExpressionDef`, `SQLSchemaResolver`, and `createSimpleSchema()`.
- Integration: every SQL datasource variant uses `SQLSchemaResolver` to resolve selected/filter/grouped paths and accumulate deduplicated joins.
- Risks / study notes: unknown leaf columns fall through to raw `${alias}.${name}`, which improves ad hoc usage but weakens strict validation; join dedup keys omit target primary key, assuming `(fromAlias, table, foreignKey, innerJoin)` uniquely determines join semantics.

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_utils.ts`
- Purpose: shared SQL string-building helpers for datagrid filters, aliases, path matching, and aggregate expression generation.
- Key symbols: `sqlValue()`, `toAlias()`, `sqlPathMatch()`, `sqlPathsIn()/NotIn()`, `filterToSql()`, `sqlAggregateExpr()`.
- Integration: used by flat/group-by/tree SQL datasources and by tree expansion/path-selection logic.
- Risks / study notes: helper coverage is intentionally SQL-string oriented, not AST-based; `ANY` maps to `MIN`, which is pragmatic but semantically loose; percentile support assumes `PERCENTILE()` exists in the target SQL environment.

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_utils_unittest.ts`
- Purpose: unit-tests SQL helper rendering for literals, aliases, path predicates, aggregate expressions, and filter SQL conversion.
- Key symbols: direct expectations for `sqlValue`, `sqlPathsIn/NotIn`, `sqlAggregateExpr`, and `filterToSql`.
- Integration: functions as regression coverage for SQL-string stability, especially around null-containing tuple paths and blob literal formatting.
- Risks / study notes: tests assert exact SQL text, so benign formatting changes will break them; there is no coverage for `toAlias()` escaping embedded quotes or for invalid/unreachable inputs.

## `sources/perfetto/ui/src/components/widgets/duration.ts`
- Purpose: Mithril widget rendering a duration value with a popup menu for copy and formatting preferences.
- Key symbols: `DurationWidget`, `formatDuration()`, `PopupMenu`, `TimestampFormatMenuItem`, `DurationPrecisionMenuItem`.
- Integration: depends on trace-level timeline settings and is reused anywhere durations appear in widget/table/detail rendering.
- Risks / study notes: special-cases `dur === -1n` as “Did not end”; menu mutates trace preferences directly, so rendering assumes surrounding state reacts to those mutations.

## `sources/perfetto/ui/src/components/widgets/duration_precision_menu_items.ts`
- Purpose: nested menu controlling `trace.timeline.durationPrecision`.
- Key symbols: `DurationPrecisionMenuItem`, internal `durationPrecisionHasEffect()`, and enum checks against `TimestampFormat`.
- Integration: used inside duration popup menus; writes directly to `trace.timeline.durationPrecision`.
- Risks / study notes: precision is disabled for some timestamp formats rather than hidden, so UX depends on tooltip/title clarity; supported formats are hard-coded in a switch.

## `sources/perfetto/ui/src/components/widgets/process.ts`
- Purpose: process reference rendering and context-menu helpers, plus registry hookup for SQL-id-based process references.
- Key symbols: `showProcessDetailsMenuItem()`, `processRefMenuItems()`, `renderProcessRef()`, and `sqlIdRegistry['process'] = createSqlIdRefRenderer(...)`.
- Integration: bridges SQL row/process identifiers into popup UI and details tabs via `ProcessDetailsTab`, `getProcessInfo()`, and global SQL ref renderer registry.
- Risks / study notes: registry registration is side-effectful at module load; `asUpid(Number(id))` narrows bigint IDs through `Number`, which is fine only if IDs stay in safe numeric range.

## `sources/perfetto/ui/src/components/widgets/query_history.scss`
- Purpose: styles the query history panel, sticky header, item hover behavior, and per-item action buttons.
- Key symbols: `.pf-query-history__header`, `__item`, `__item-buttons`, hover overlay text `"Doubleclick to re-run"`.
- Integration: paired with `query_history.ts`; uses theme CSS vars and a `color_hover()` helper from the wider style system.
- Risks / study notes: hover-only visibility for buttons may be poor on touch devices; sticky buttons inside scrollable items can create odd overlay behavior.

## `sources/perfetto/ui/src/components/widgets/query_history.ts`
- Purpose: query-history UI plus localStorage-backed history management with starring, editing, rerunning, and deletion.
- Key symbols: `QueryHistoryComponent`, `HistoryItemComponent`, internal `HistoryStorage`, `QUERY_HISTORY_SCHEMA` (`zod`), and singleton `queryHistoryStorage`.
- Integration: UI reads singleton state directly; `runQuery`/`setQuery` are injected callbacks; persistence key is fixed as `queryHistory`.
- Risks / study notes: storage singleton is module-global and mutable, which simplifies sharing but complicates isolation; ordering mixes starred and unstarred by rendering starred first while preserving overall stored recency indexes.

## `sources/perfetto/ui/src/components/widgets/query_history_unittest.ts`
- Purpose: verifies `HistoryStorage` behavior for insertion order, reruns, starring, max-unstarred eviction, removal, and persistence.
- Key symbols: direct mutation of `queryHistoryStorage.data`, `maxItems`, and localStorage assertions.
- Integration: regression coverage for singleton storage rules that the UI relies on.
- Risks / study notes: tests mutate global singleton state and restore `maxItems` manually; coverage does not exercise malformed localStorage JSON or schema-repair behavior.

## `sources/perfetto/ui/src/components/widgets/sched.ts`
- Purpose: renders references to `sched_slice` rows and provides navigation helpers into current trace selection.
- Key symbols: `goToSchedSlice()`, `SchedRef`, `trace.selection.selectSqlEvent('sched_slice', ...)`.
- Integration: used by table/detail renderers for sched-related IDs; renders an `Anchor` with update-selection icon.
- Risks / study notes: default `switchToCurrentSelectionTab` is `true`, so using this component changes both selection and UI tab unless callers override.

## `sources/perfetto/ui/src/components/widgets/slice.ts`
- Purpose: renders slice references and registers SQL-id resolution for slice IDs.
- Key symbols: `sliceRef()`, `TrackEventRef`, `sqlIdRegistry['slice']`, async fetch via `getSlice()`.
- Integration: connects generic SQL reference rendering to slice-specific fetching and UI navigation.
- Risks / study notes: like process refs, it converts bigint IDs through `Number`; unknown IDs degrade gracefully to `"Unknown slice ${id}"`.

## `sources/perfetto/ui/src/components/widgets/sql/details/details.ts`
- Purpose: generic schema-driven SQL details-tree renderer that fetches one row plus dependent arg sets and SQL-id references, then renders a `Tree`.
- Key symbols: `DetailsSchema` namespace builders, `Details`, `DataController`, `resolve()`, `renderValue()`, `SqlIdRefRenderer`, and internal resolved schema/index types.
- Integration: central abstraction for details tabs/widgets; ties together SQL row fetching, arg expansion (`getArgs`), typed renderers (`DurationWidget`, `TimestampWidget`, `SqlRef`), and registry-driven SQL references.
- Risks / study notes: fetch logic assumes row lookup by `WHERE id = ${this.id}` and builds SQL by interpolation; some render branches are intentionally lossy (`interval` currently only renders duration, not timestamp/thread context); async fetch side-effects redraw globally via `raf.scheduleFullRedraw()`.

## `sources/perfetto/ui/src/components/widgets/sql/details/sql_ref_renderer_registry.ts`
- Purpose: minimal registry and typed helper for SQL-id renderers used by details views and widget reference resolution.
- Key symbols: `createSqlIdRefRenderer<Data>()` and mutable `sqlIdRegistry`.
- Integration: feature modules register handlers by table name, and `Details`/other consumers use the registry for fetch+render indirection.
- Risks / study notes: registry is global mutable state with no duplicate-key protection; typing is enforced only at helper creation time, not at registry lookup boundaries.

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/aggregations.ts`
- Purpose: defines pivot-table aggregation model and JS-side aggregation math for building/combining tree nodes.
- Key symbols: `Aggregation`, `BasicAggregation`, `expandAggregations()`, `basicAggregations`, `getAggregationValue()`.
- Integration: used by `PivotTableState` to expand non-associative `average` into SQL-pushable `sum` + `count`, and by `PivotTreeNode` to roll values up client-side.
- Risks / study notes: mixed numeric types often collapse to `null` except matching `number`/`bigint` pairs; `average` computes through JS `Number`, so bigint precision is lost.

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/ids.ts`
- Purpose: centralizes stable IDs/labels for pivot columns and aggregations.
- Key symbols: `pivotId()`, `aggregationId()`, `aggregationLabel()`.
- Integration: IDs are used as row keys, alias mapping, sort identity, and collision prevention when expanding higher-level aggregations.
- Risks / study notes: the important design point is that aggregation IDs always include the source column, preventing `count(1)` vs `count(dur)` collisions.

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/ids_unittest.ts`
- Purpose: regression coverage for aggregation ID uniqueness and builtin-count labeling.
- Key symbols: `builtinCount()`, `countOfDur()`, and the collision regression tied to Perfetto issue `#4671`.
- Integration: protects `ids.ts` plus `expandAggregations()` behavior used by pivot-table state/tree construction.
- Risks / study notes: tests are narrowly scoped but high-value because ID collisions silently corrupt aggregation totals.

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table.scss`
- Purpose: lightweight styling for pivot-table total row emphasis and indentation spacer.
- Key symbols: `.pf-pivot-table__total-values`, `.pf-pivot-table__cell--indent`.
- Integration: complements `pivot_table.ts` rendering of total rows and child indentation affordances.
- Risks / study notes: styling is intentionally minimal; most layout behavior comes from the shared `Grid` widget, not this SCSS.

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table.ts`
- Purpose: Mithril UI for displaying client-side pivot trees in a grid with sortable/reorderable pivot and aggregation columns.
- Key symbols: `PivotTable`, dynamic `GridColumn` construction, `renderPivotColumnMenu()`, `renderAggregationColumnMenu()`, and row rendering using `PivotTreeNode.getPivotDisplayStatus()`.
- Integration: consumes `PivotTableState`, `SelectColumnMenu`, shared `Grid` components, and aggregation/pivot ID helpers; supports extra per-row action buttons.
- Risks / study notes: expansion state here is UI-local (`node.collapsed`) and not persisted externally; root-row rendering uses a “Total values” convention in the first pivot column rather than true spanning.

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table_state.ts`
- Purpose: state manager for client-side pivot-table queries, sort order, column movement, filters, and async reloads.
- Key symbols: `PivotTableState`, `SortOrder`, `reload()`, `buildQuery()`, `loadData()`, `pivotSqliteAlias()`, `aggregationSqliteAlias()`.
- Integration: observes shared `Filters`, emits SQL through `buildSqlQuery()`, fetches rows from trace engine, and reconstructs a `PivotTreeNode` tree while preserving old expansion state.
- Risks / study notes: reload reuse is based on filter equality plus required column IDs, not literal query equality; data is remapped from SQLite-safe aliases back to human-readable IDs after fetch; sort changes can re-sort existing tree without requerying.

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_tree_node.ts`
- Purpose: client-side hierarchical pivot tree structure with aggregation rollups, expansion state, sorting, and filter derivation.
- Key symbols: `PivotTreeNode.buildTree()`, `aggregationValuesSelf`, `aggregationValues`, `listDescendants()`, `copyExpandedState()`, `getFilters()`, and static `compare()`.
- Integration: built from grouped SQL rows produced by `PivotTableState`; feeds `PivotTable` row rendering and “add filter from row” style interactions through generated `StandardFilters`.
- Risks / study notes: nodes with exactly one child are auto-expanded/skipped in listing, which changes visible row count semantics; sorting only compares sibling nodes and depends on aggregation/pivot IDs remaining valid after column edits.

## `sources/perfetto/ui/src/components/widgets/sql/table/columns.ts`
- Purpose: converts raw SQL table definitions and type metadata into rich `TableColumn` objects with rendering, derived-column discovery, and context menus.
- Key symbols: `resolveTableDefinition()`, `createTableColumn()`, `StandardColumn`, `TimestampColumn`, `DurationColumn`, `IdColumn`, `ArgSetIdColumn`, `PrintArgsColumn`, and numerous specialized `*_IdColumn` factories.
- Integration: core table subsystem bridge between SQL metadata and UI widgets such as `Timestamp`, `DurationWidget`, `SchedRef`, `TrackEventRef`, process/thread details menus, and args expansion.
- Risks / study notes: many ID renderers cast bigint IDs through `Number`; `ArgColumn`/`PrintArgsColumn` rely on JSON payload conventions from `args` and `__intrinsic_arg_set_to_json`; `IdColumn.listDerivedColumns()` exposes join-derived columns lazily, which is powerful but schema-coupled.

## `sources/perfetto/ui/src/components/widgets/sql/table/filters.ts`
- Purpose: defines reusable SQL-table filter objects, mutable filter collections with observers, and chip-bar rendering.
- Key symbols: `Filter`, `Filters`, `isFilterEqual()`, `areFiltersEqual()`, `renderFilters()`, and `StandardFilters`.
- Integration: shared by table and pivot-table state; filters carry both SQL op renderers and source `SqlColumn[]`, letting query builders substitute actual column SQL later.
- Risks / study notes: observer list is plain callbacks despite the comment mentioning `WeakRef`; equality relies on function identity for `op`, so semantically identical dynamically created filters compare unequal unless they share the same closure/function.

## `sources/perfetto/ui/src/components/widgets/sql/table/menus/add_column_filter_menu.ts`
- Purpose: menu UI for adding typed column filters interactively from a table column.
- Key symbols: `FILTERS`, `ParametrizedColumnFilter`, `parseValueByType()`, `autoDetectValue()`, `renderColumnFilterOptions()`.
- Integration: plugs into table column menus, writing new filter objects into `SqlTableState.filters`.
- Risks / study notes: user input is converted to SQL text immediately via `sqlValueToSqliteString`; boolean filtering normalizes to `1`/`0`; unsupported type parsing falls back to string/number autodetection, which may surprise for ambiguous numeric-looking text.

## `sources/perfetto/ui/src/components/widgets/sql/table/menus/cast_column_menu.ts`
- Purpose: menu and wrapper type for reinterpreting/casting table columns to different Perfetto SQL types.
- Key symbols: `CASTS`, `CastColumn`, `renderCastColumnMenu()`, and use of `SqlExpression`/`underlyingSqlType()`.
- Integration: enables per-column UI casts in table state by replacing a column with a wrapped column whose rendering matches the chosen type.
- Risks / study notes: if underlying SQL storage types already match, the code skips emitting `CAST(...)` and only changes UI interpretation; this is efficient but means semantic reinterpretation is trusted to the caller rather than enforced by SQL.
