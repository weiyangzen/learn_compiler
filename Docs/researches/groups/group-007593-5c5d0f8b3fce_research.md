## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_function_modal.ts`
Purpose: shared state/helpers/UI for the “Apply function” modal in the Data Explorer add-columns flow.

Important symbols/configuration:
- `FunctionModalState` tracks two-step flow: `'select'` then `'configure'`.
- `createFunctionModalState()` initializes new/edit state and, in edit mode, locates the referenced function by name across `sqlModules.listModules()`.
- `buildFunctionExpression()` serializes current bindings into `fn(arg1, arg2, ...)`.
- `getColumnsForArgType()` filters source columns by parsed Perfetto SQL type; quantitative args accept any quantitative source type, string args only string, unknown types fall back to “show all”.
- `isFunctionModalValid()` enforces selected function, non-empty/valid column name, and non-empty bindings for every declared arg.
- `createFunctionColumn()` converts modal state into `NewColumn` with `type: 'function'`, module/function metadata, and parsed return `sqlType`.
- `FunctionSelectStep` wraps `FunctionList`; `FunctionConfigureStep` renders function info, arg pickers, optional custom-expression text input, name input, and preview.

Dependencies:
- Mithril UI primitives plus shared widgets (`Select`, `TextInput`, `Form`, `FormSection`).
- `FunctionList` / `FunctionWithModule`.
- SQL module metadata from `SqlModules`.
- type parsing utilities from `perfetto_sql_type`.

Integration role:
- Used by `AddColumnsNode.showFunctionModal()` to keep modal logic testable and separate from the node class.

Risks:
- Edit-mode lookup matches only `functionName`, not module key, so duplicate function names across modules could restore the wrong function.
- `buildFunctionExpression()` emits empty placeholders for missing bindings (`fn(col1, )`), relying on higher-level validation to block submission.
- `FunctionConfigureStep` reads bindings by array index, while expression building/validation also searches by `argName`; mixed conventions could drift if caller mutates bindings oddly.
- Custom expressions are passed through verbatim with no syntax validation here.

Study notes:
- Good example of separating modal state logic from the node controller.
- Return-type preservation is intentionally best-effort via `parseReturnType()`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_function_modal_unittest.ts`
Purpose: unit coverage for the pure helpers in the function modal module.

Important symbols/configuration:
- Local mock builders: `createMockFunction`, `createMockModule`, `createMockSqlModules`, `createMockColumnInfo`.
- Tests cover:
  - expression generation for zero/single/multi-arg functions and missing bindings,
  - arg-type column filtering for numeric/string/unknown types,
  - modal validation rules,
  - `createFunctionColumn()` output shape and type parsing,
  - edit/new initialization in `createFunctionModalState()`.

Dependencies:
- Imports only the helper functions/types under test and Perfetto SQL type constants.

Integration role:
- Encodes expected modal behavior independently of Mithril rendering, which makes refactors safer.

Risks:
- The “missing binding” expectation explicitly accepts malformed SQL text (`test_func(col1, )`); this documents current behavior but also normalizes a weak lower-level API.
- `createFunctionModalState()` fallback test checks only missing selection, not whether other fields remain minimally sane.

Study notes:
- Tests show intended semantics: unknown arg/column types are permissive, and function columns preserve module and parsed return type.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node.scss`
Purpose: minimal styling for the add-columns node summary list.

Important symbols/configuration:
- `.pf-added-columns-list`: vertical flex list with 8px spacing and vertical padding.
- `.pf-section-spacer`: 8px top margin used between joined-column and computed-column detail blocks.

Dependencies:
- Pure SCSS; no imports.

Integration role:
- Supports `renderAddedColumnsList()` and `nodeDetails()` layouts in `AddColumnsNode`.

Risks:
- Very local styling only; no obvious logic risk.

Study notes:
- Indicates the node relies on existing shared list-item styling elsewhere and adds only spacing here.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node.ts`
Purpose: implements the `Add Columns` query-builder node, covering joins from another source plus computed columns from expressions, switch/if logic, args extraction, and stdlib function application.

Important symbols/configuration:
- Constructor normalizes `AddColumnsNodeAttrs`, establishes one secondary input port named `Table`, and defaults `autoExecute` to `true`.
- `finalCols` merges:
  - primary/source columns,
  - selected join columns from `rightNode` with alias/type overrides,
  - valid computed columns, preserving `sqlType` if stored or inferring from simple source-column references, else defaulting to `INT`.
- `getColumnNameError()` enforces identifier shape `[A-Za-z0-9_]` and detects collisions against source, joined, and computed columns.
- Join helpers:
  - `getJoinSuggestions()` inspects source column types for `joinid` with source table/column metadata.
  - `getTableColumns()` / private `getTable()`.
  - `isApplyDisabled()` and `getJoinColumnErrors()` gate modal submission and alias conflicts.
- Args extraction:
  - `getArgSetIdColumns()` finds `arg_set_id` typed columns.
  - `fetchAvailableArgKeys()` queries the trace engine against the materialized primary-input table and `args` table.
- Modal flows:
  - `showJoinModal()`, `showComputedColumnModal()`, `showArgsModal()`, `showFunctionModal()`.
  - Function modal delegates most state/validation/serialization to `add_columns_function_modal.ts`.
- Rendering:
  - `nodeSpecificModify()` exposes action buttons.
  - `renderAddedColumnsList()` / `renderJoinedColumnsRow()` / `renderComputedColumnListItem()`.
  - `renderSuggestionMode()` and `renderJoinConfiguration()` split guided join vs connected-node configuration.
  - `renderComputedColumn()` chooses expression vs switch vs if editor.
- Query generation:
  - `validate()` ensures upstream validity and join-column presence when a right node exists.
  - `getStructuredQuery()` emits either passthrough, `withSelectColumns`, or `withAddColumnsAndExpressions`, collecting `referencedModule` values from computed columns.

Dependencies:
- Core query-node infrastructure, `StructuredQueryBuilder`, protobuf types, trace engine access, SQL type utilities.
- Extensive Mithril/shared widget usage.
- Helper components/modules: join/configuration/suggestion modals, switch/if components, function modal helpers, type selector, node docs.

Integration role:
- Central orchestration point for multiple add-column strategies and for converting UI state into structured SQL-query protobufs.

Risks:
- `createFunctionModalState()` edit restore is name-based only, and `showFunctionModal()` force-unwraps `this.context.sqlModules!`; missing module metadata would break function selection flow.
- `showArgsModal()` and function/custom-expression paths accept raw SQL fragments; correctness and safety depend on later query builder/engine semantics.
- `finalCols` mutates `col.sqlType` when inferring from a simple source reference, so read access has side effects.
- `clone()` shallow-copies `suggestionSelections` object values; inner arrays are shared.
- `renderComputedColumnListItem()` removes computed columns via in-place `splice`, unlike most immutable updates.
- `validate()` does not reject duplicate names or invalid computed expressions directly; invalid computed columns are mostly skipped during query construction.

Study notes:
- This file is the behavioral hub for add-column features; read alongside `add_columns_types.ts`, `computed_column_components.ts`, and `add_columns_function_modal.ts`.
- Structured-query generation deliberately keeps passthrough nodes in the chain even when they add nothing.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node_unittest.ts`
Purpose: targeted tests for `AddColumnsNode` query generation and join-modal apply-state logic.

Important symbols/configuration:
- Mock primary/secondary nodes emit small `PerfettoSqlStructuredQuery` tables and typed columns.
- `getStructuredQuery` tests cover:
  - computed-columns-only mode,
  - passthrough with no additions,
  - skipping invalid computed columns,
  - combining join-selected columns with computed expressions,
  - handling computed columns even when a secondary node exists but no join columns are selected,
  - propagation of referenced modules.
- `isApplyDisabled` tests cover empty join columns and missing selected columns.

Dependencies:
- `createMockNode`, `createColumnInfo`, and connection helpers from test utils; protobuf classes.

Integration role:
- Protects the key regression mentioned in comments: computed columns should not disappear when join columns are also configured.

Risks:
- Tests do not cover UI-heavy paths like `showArgsModal()` or `showFunctionModal()`.
- No direct coverage for alias collision logic, `finalCols` type inference, or `clone()` behavior.

Study notes:
- Good summary of intended query-builder semantics without needing full UI context.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_suggestion_modal.ts`
Purpose: Mithril component for the guided join-suggestion modal shown before a secondary input is connected.

Important symbols/configuration:
- `AddColumnsSuggestionModalAttrs` supplies suggested join targets, selected table/columns, alias map, and callbacks for selection/alias updates.
- `oncreate()` auto-selects the table when exactly one suggestion exists.
- `view()` handles three states:
  - no suggestions: informational fallback,
  - selectable table list / readonly single-table display,
  - join-source card plus side info panel.
- Uses `columnInfoFromSqlColumn()` to adapt table metadata into `ColumnInfo` with `checked` and `alias`.
- Displays:
  - info callout when a table is selected but no columns are chosen,
  - issue list for duplicate/conflicting selected aliases.

Dependencies:
- Mithril and shared widgets (`Select`, `Callout`, `Form`, `FormSection`).
- Query-builder widgets like `JoinSourceCard`, `TableDescription`, `ResultsPanelEmptyState`, `IssueList`, `OutlinedFieldReadOnly`.
- SQL schema types `SqlTable` / `SqlColumn`.

Integration role:
- Pure presentation layer consumed by `AddColumnsNode.renderSuggestionMode()`.

Risks:
- Auto-selection occurs in `oncreate()` only; later prop changes to a single-suggestion state would not auto-select.
- Conflict display is selection-based only; user can still type aliases that become conflicting until higher-level apply disabling blocks submission.

Study notes:
- The component keeps join-column choice fixed in suggestion mode; the target column comes from `joinid` metadata.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_types.ts`
Purpose: shared type definitions for add-columns state and serialization.

Important symbols/configuration:
- `IfClause`, `SwitchCase`: building blocks for CASE-based computed columns.
- `FunctionArgBinding`: maps function arg name to either a source column or custom expression, with `isCustomExpression` flag.
- `NewColumn`: union-like shape for plain expressions plus `switch`, `if`, and `function` computed columns; also stores `module`, function metadata, and persisted `sqlType`.
- `AddColumnsNodeAttrs`: serializable node state for join selection, guided suggestions, alias/type overrides, guided-connection flag, and computed columns.

Dependencies:
- `PerfettoSqlType`.

Integration role:
- Shared contract across `AddColumnsNode`, function modal helpers, and switch/if UI components.

Risks:
- `NewColumn.type` is optional, so plain expressions are distinguished by absence rather than an explicit discriminator.
- `columnAliases` / `suggestionAliases` / `columnTypes` are keyed only by column name, which can be limiting if duplicate names appear in different suggested tables.

Study notes:
- This is the schema to track when reviewing serialization/deserialization compatibility for the add-columns node.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node.scss`
Purpose: styling for aggregation node details text.

Important symbols/configuration:
- Imports `../common`.
- `.pf-aggregation-node-details` adds top padding, small font, and lighter text color.

Dependencies:
- Shared SCSS variables/mixins from `../common`.

Integration role:
- Styles the `nodeDetails()` output from `AggregationNode`.

Risks:
- No code-path risk; purely presentation.

Study notes:
- Styling implies node-details text is intentionally compact and secondary to editor controls.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node.ts`
Purpose: implements aggregation/group-by query-builder node, including UI editing, validation, output-column typing, protobuf conversion, and structured-query generation.

Important symbols/configuration:
- Serializable types:
  - `AggregationNodeAttrs` with `groupByColumns` and `aggregations`.
  - `Aggregation` with optional selected column, op, result name, percentile, and cached `isValid`.
- `finalCols` returns checked group-by columns plus only valid aggregation outputs; result names come from explicit `newColumnName` or `placeholderNewColumnName()`.
- `updateGroupByColumns()` refreshes selectable group-by columns from upstream `finalCols`, preserving checked state and retaining missing checked columns as placeholders.
- `validate()` checks:
  - primary input exists and validates,
  - checked group-by columns still exist upstream,
  - at least one checked group-by or valid aggregation exists,
  - no duplicate output names across group-by and aggregation results.
- UI:
  - `renderGroupBySection()` uses `OutlinedMultiSelect`.
  - `renderAggregationsList()` uses `InlineEditList`.
  - `renderAggregationFormControls()` dynamically shows op selector, optional column selector, percentile input, and result-name field.
- Query generation:
  - `getStructuredQuery()` builds `AggregationSpec[]`, maps UI `COUNT(*)` to proto `COUNT`, calls `StructuredQueryBuilder.withGroupBy()`, then overwrites `sq.selectColumns` to exactly match group-by columns plus aggregate result names.
- Serialization helpers:
  - `deserializeState()` migrates legacy `COUNT_ALL` to `COUNT(*)`.
  - `createGroupByProto()`, `GroupByAggregationAttrsToProto()`, `stringToAggregateOp()`.
- Type/validation helpers:
  - `validateAggregation()`,
  - `placeholderNewColumnName()`,
  - `getAggregationResultType()` preserves input type for `SUM/MIN/MAX`, returns `DOUBLE` for mean/median/weighted mean/percentile, `INT` for count-family ops.
- `AGGREGATION_OPS` enumerates supported UI operations.

Dependencies:
- Query-node infrastructure, protobufs, SQL type constants, `StructuredQueryBuilder`, `isColumnValidForAggregation`, UI widgets, and `NodeIssues`.

Integration role:
- Converts visual aggregation configuration into typed output columns and protobuf group-by specs, and serves as the source of truth for aggregation validity.

Risks:
- `agg.isValid` is mutable cached state; UI and query generation both rewrite it, so consumers must not treat it as authoritative without revalidation.
- Column selector sources from `this.attrs.groupByColumns`, which is really the upstream-column catalog, not just checked columns; naming is slightly misleading.
- `validateAggregation()` does not enforce result-column identifier syntax, only structural/type validity.
- `getStructuredQuery()` always rewrites `selectColumns`; that is intentional here but easy to break if upstream builder behavior changes.
- `stringToAggregateOp()` throws on unknown strings, so invalid persisted ops can fail hard unless caught by migration/validation paths.

Study notes:
- Read this as two layers: UI/editor state management and structured-query/proto translation.
- `COUNT(*)` is explicitly a UI-only spelling that maps to proto `COUNT` with no column.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/aggregation_node_unittest.ts`
Purpose: broad unit coverage for aggregation placeholders, validation semantics, serialization/deserialization behavior, node validation, and output type propagation.

Important symbols/configuration:
- Tests verify placeholder naming for multiple ops including `COUNT(*)`, `PERCENTILE`, `MEDIAN`, and incomplete aggregations.
- Validation tests cover percentile bounds/requirements and column requirements for non-count ops.
- Serialization/deserialization tests confirm state shape preservation and legacy `COUNT_ALL` migration.
- Node validation tests cover:
  - group-by only,
  - aggregations only,
  - both together,
  - missing input,
  - missing upstream columns,
  - invalid aggregations.
- Type propagation tests assert result `PerfettoSqlType` for count/int-preserving/double-returning operations and preservation of checked group-by column types.

Dependencies:
- Shared test helpers and `PerfettoSqlTypes`.

Integration role:
- Documents the intended contract of `AggregationNode`, especially output type semantics and legacy-state migration.

Risks:
- Several “validation” tests manually simulate validity logic instead of calling `validateAggregation()` or `node.validate()`, so they can drift from production behavior.
- Serialization tests mostly inspect in-memory attrs, not actual proto output.

Study notes:
- The type-propagation tests are especially useful when changing aggregation ops or SQL type rules.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/chart_type_registry.ts`
Purpose: declarative registry for supported visualization/chart types and their UI/data capabilities.

Important symbols/configuration:
- `ChartTypeDefinition` encodes metadata:
  - identity (`type`, `label`, `icon`),
  - capability flags (`supportsAggregation`, `supportsBinning`, `requiresNumericDimension`, `supportsYColumn`, `supportsGroupColumn`, `supportsSizeColumn`),
  - picker labels and description.
- `CHART_TYPES` lists supported types in UI order: `bar`, `histogram`, `line`, `scatter`, `pie`, `treemap`, `boxplot`, `heatmap`, `cdf`, `scorecard`.
- `getChartTypeDefinition()` performs registry lookup.
- `isValidChartType()` validates arbitrary strings against the registry.

Dependencies:
- Only the `ChartType` union from `visualisation_node`.

Integration role:
- Central capability table likely consumed by chart config UI and data-loading/rendering logic referenced in comments.

Risks:
- Registry correctness depends on sync with the `ChartType` union and implementation files; comments note manual multi-file coordination.
- Capability flags are descriptive only; misuse elsewhere could create impossible UI combinations if not consistently honored.

Study notes:
- This file is intentionally extensibility-oriented: adding a chart type is a registry-driven workflow.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/computed_column_components.ts`
Purpose: reusable Mithril editors for CASE-based computed columns: switch-style and if/else-style.

Important symbols/configuration:
- `SwitchComponent`:
  - Requires `column.type === 'switch'`.
  - Lets user select `switchOn` column, toggle `useGlob` for string columns, manage `cases`, and set `defaultValue`.
  - `updateExpression()` compiles state into SQL `CASE WHEN <switchOn> <op> <when> THEN <then> ... ELSE ... END`, where `<op>` is `=` or `GLOB`.
- `IfComponent`:
  - Requires `column.type === 'if'`.
  - Manages ordered `clauses` and optional `elseValue`.
  - `updateExpression()` compiles into `CASE WHEN <if> THEN <then> ... ELSE ... END`.
- Both use `OutlinedField`, `FormListItem`, and `AddItemPlaceholder`; `SwitchComponent` also uses shared `Switch`.

Dependencies:
- Mithril, shared form widgets, `ColumnInfo`, and `NewColumn`.

Integration role:
- Embedded by `AddColumnsNode.renderComputedColumn()` for modal editing of switch/if computed columns.

Risks:
- SQL fragments are assembled from raw user-entered strings with no quoting or syntax checks.
- `IfComponent`’s UI hides “Add ELSE IF” after an ELSE exists, preventing further clause growth once else is introduced.
- `SwitchComponent` compares using raw `when` text; callers/users must include appropriate SQL literals or patterns themselves.

Study notes:
- These components treat `expression` as a derived field; edits mutate the passed `NewColumn` object in place and notify via `onchange()`.
