## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_node.ts`
- Purpose: `FilterNode` implements query-builder filtering in two modes: structured UI filters (`attrs.filters` + `filterOperator`) and freeform SQL `WHERE` clause (`sqlExpression`). It preserves upstream columns unchanged via `finalCols`.
- Important symbols/config: `FilterNodeAttrs`; constructor migration that reparses serialized string filter values with `parseFilterValue`; `isFilterValid()` now validates both filter shape and referenced column existence in `sourceCols`; `handleModeSwitch()`, `showSqlExpressionModal()`, `truncateSql()`.
- Dependencies: Mithril UI widgets, `UIFilter` helpers from `operations/filter`, `StructuredQueryBuilder`, generated `protos`, `NodeIssues`, modal/editor components, and upstream `QueryNode`/`NodeContext`.
- Integration role: acts as a pass-through node unless valid filters exist. `getStructuredQuery()` emits either `ExperimentalFilterGroup` from freeform SQL or `createExperimentalFiltersProto(...)` from structured filters; otherwise returns `StructuredQueryBuilder.passthrough(...)` to keep node ID/reference chain intact.
- Risks/study notes: validation only checks graph/input/column availability, not SQL syntax correctness in freeform mode. Invalid structured filters are silently excluded from details/query generation rather than hard-failing. `context.autoExecute` is toggled by mode, so execution behavior depends on UI state. Value rendering/editing stringifies arrays and scalars uniformly, which may deserve extra inspection if multi-value operators exist.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_node_unittest.ts`
- Purpose: regression tests for filter invalidation when upstream `ModifyColumnsNode` renames or removes columns.
- Important symbols/config: uses `createMockSourceNode`, `createColumnInfo`, `connectNodes`; constructs `ModifyColumnsNode` with aliased or unchecked columns and verifies `FilterNode.sourceCols` no longer expose old names.
- Dependencies: `FilterNode`, `ModifyColumnsNode`, `UIFilter`, test utilities.
- Integration role: covers the contract that filter validity is based on downstream-visible `finalCols`, not original source schema.
- Risks/study notes: assertions on `nodeDetails()` only check `content` existence, not exact rendered message, so UI regressions could slip through. Comments mention a prior failure mode where structural validation ignored column existence; these tests document the intended fix.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/group_node_unittest.ts`
- Purpose: unit coverage for `GroupNode` construction, validation, cloning, passthrough query generation, and secondary input port naming.
- Important symbols/config: `ExternalGroupConnection`, `createGroupFromSelection`, `unwrapResult`, `expectValidationSuccess`, `STANDARD_TABLE_COLUMNS`.
- Dependencies: `GroupNode`, `NodeType`, graph/test utilities.
- Integration role: codifies group semantics as a graph wrapper with delegated output schema from `endNode`, required inner graph validity, and clone-time remapping of inner nodes plus external connections.
- Risks/study notes: tests exercise object remapping heavily, especially clone behavior. They verify source node preservation for external edges while requiring cloned inner targets, which is central to correct group serialization/rewiring.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/index.ts`
- Purpose: `GroupNode` encapsulates an inner subgraph as one query node with external input ports and a single output represented by `endNode`.
- Important symbols/config: `GroupNodeAttrs.name`; `ExternalGroupConnection` records outside-source to inner-target mapping; constructor builds `secondaryInputs.connections` keyed by `groupPort`; `onPrevNodesUpdated()` synchronizes group port rewires back into inner nodes.
- Dependencies: Mithril, `QueryNode`/`SecondaryInputSpec`, `StructuredQueryBuilder`, `TextInput`, `InnerGraphPreview`, `perfettoSqlTypeToString`.
- Integration role: exposes inner graph output schema through `finalCols`, UI editing for name/preview/output columns, validation that all external ports are wired, and `getStructuredQuery()` as a passthrough query whose `innerQueryId` is the inner `endNode`.
- Risks/study notes: `clone()` reuses `this.context`, so cloned groups share callbacks/context state. Validation intentionally checks `secondaryInputs.connections` instead of trusting inner node pointers, because stale inner references can remain after disconnects. `getStructuredQuery()` does not rebuild inner SQL; it depends on inner nodes already being correctly wired.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/inner_graph_preview.ts`
- Purpose: read-only visualizer for a `GroupNode`’s inner subgraph using the generic `NodeGraph` widget.
- Important symbols/config: local view state `recentered`/`lastInnerNodeCount`; docked-node detection via `singleNodeOperation(...)`; synthetic external input nodes named `__input_${groupPort}`; stable IDs keyed by `groupPort`.
- Dependencies: Mithril, `NodeGraph`, `buildReadOnlyNodeConfig`, `singleNodeOperation`, `GroupNode`.
- Integration role: translates the inner grouped graph plus `externalConnections` into display nodes/connections, preserving port indexing even for docked/single-operation nodes, and auto-recenters once after render.
- Risks/study notes: connection/port calculations are sensitive to `singleNodeOperation` offset rules; incorrect offsets would misalign rendered ports. Preview uses inner node IDs directly, so clone/remap correctness upstream matters for stable visualization.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/interval_intersect_node.ts`
- Purpose: `IntervalIntersectNode` intersects multiple interval-like inputs and exposes intersection plus per-input interval provenance columns.
- Important symbols/config: `IntervalIntersectNodeAttrs.partitionColumns` and `tsDurSource`; `inputNodesList` sorted from `secondaryInputs.connections`; `finalCols` logic that emits `ts`/`dur`, optional unsuffixed `id`, partition columns, unique non-duplicated payload columns, and per-input `id_N`/`ts_N`/`dur_N`.
- Dependencies: Mithril, generated `protos`, `StructuredQueryBuilder`, SQL type helpers (`PerfettoSqlTypes`, `typesEqual`, `perfettoSqlTypeToString`), UI widgets, `notifyNextNodes`, `getCommonColumns`, `NodeIssues`.
- Integration role: validates that at least two inputs exist and each supplies `id`/`ts`/`dur`; supports partition-by common columns and choosing whether top-level `id/ts/dur` come from the intersection or a specific input; emits structured query through `StructuredQueryBuilder.withIntervalIntersect(...)` plus `selectColumns` alias rewrites from `buildSelectColumns()`.
- Risks/study notes: duplicate non-core columns are dropped entirely rather than renamed. Partition columns with inconsistent types only warn to console and use the first input’s type. `cleanupPartitionColumns()` deliberately preserves invalid partition selections so validation can surface the error. `portNames` returns `Input ${portIndex}`, which is zero-based in code/UI labels here, unlike some other nodes.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/interval_intersect_node_unittest.ts`
- Purpose: broad coverage for interval intersection schema derivation, validation, cloning/serialization, downstream `ModifyColumnsNode` integration, and `tsDurSource` behavior.
- Important symbols/config: `makeIIN(...)` helper, `createMockIntervalNode`, `notifyNextNodes`, SQL type fixtures via `PerfettoSqlTypes`, and many assertions on `finalCols` names/types.
- Dependencies: `IntervalIntersectNode`, `ModifyColumnsNode`, `QueryNode`, graph/test utilities, SQL type helpers.
- Integration role: documents expected column layout and downstream propagation semantics, especially type stability for `ts`/`dur`, partition columns, and dynamic changes to `tsDurSource` or partition selection.
- Risks/study notes: tests explicitly accept undefined input nodes in some edge paths and expect graceful schema handling, so production code is intentionally tolerant in `finalCols` even if validation later fails. Several tests verify preservation of user-modified downstream types, indicating type propagation is a sensitive contract.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/join_node.ts`
- Purpose: `JoinNode` joins exactly two sources with either equality-based or freeform SQL join conditions and explicit column selection from both sides.
- Important symbols/config: `JoinNodeAttrs` stores aliases, join mode/type, condition fields, and persisted `leftColumns`/`rightColumns`; `updateColumnArrays()` rebuilds column descriptors from connected nodes while preserving checked state, aliases, and `typeUserModified`.
- Dependencies: Mithril, `getSecondaryInput`, generated `protos`, `StructuredQueryBuilder.withJoin`, `JoinConditionSelector`, `JoinConditionDisplay`, `ResizableSqlEditor`, `Switch`, `NodeIssues`.
- Integration role: validation enforces exactly two sources, required aliases, condition completeness, upstream validity, and at least one selected output column. `getStructuredQuery()` maps UI state into either equality or freeform `JoinCondition` and populates `selectColumns` from checked output columns, including aliases.
- Risks/study notes: constructor defaults `autoExecute` to false and mode switch only enables it for equality mode. Column selection defaults to unchecked on first initialization, so a newly connected join is invalid until the user selects outputs. Freeform SQL is only checked for non-empty text, not syntax or alias correctness.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/join_node_unittest.ts`
- Purpose: tests join-node defaults, column-selection behavior, validation rules, structured-query generation, and serialization round-trip of checked/aliased columns.
- Important symbols/config: local `createJoinNodeWithInputs(...)` helper, `createCheckedColumns(...)`, mock nodes with custom `getStructuredQuery()`, and assertions over `experimentalJoin` plus `selectColumns`.
- Dependencies: `JoinNode`, `QueryNode`, `ColumnInfo`, `protos`, test utilities.
- Integration role: captures the important persisted-state contract that column checked flags and aliases survive deserialization and reconnection. Also documents that constructor-populated columns start unchecked when no saved state exists.
- Risks/study notes: tests use simplified `ColumnInfo` objects without type/description fields, so only join-specific state is under test. Equality/freeform query assertions focus on proto shape rather than full SQL semantics.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/limit_and_offset_node.ts`
- Purpose: `LimitAndOffsetNode` applies row limiting and skipping while otherwise passing upstream columns through unchanged.
- Important symbols/config: `LimitAndOffsetNodeAttrs.limit/offset` with defaults `10` and `0`; `nodeDetails()` summarizes active limit/offset; `nodeSpecificModify()` uses `InlineField` number inputs with non-negative integer validation.
- Dependencies: Mithril, `StructuredQueryBuilder.withLimitOffset`/`passthrough`, `setValidationError`, `createErrorSections`, `loadNodeDoc`.
- Integration role: validates only that a primary input exists and is valid. `getStructuredQuery()` becomes a passthrough when neither meaningful limit nor offset is set, preserving node identity in the query chain.
- Risks/study notes: UI input handlers keep the previous value on invalid parse rather than clearing or erroring immediately. Validation does not re-check numeric bounds from attrs, so malformed serialized state could rely on UI-side normalization or builder behavior.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_enum_utils.ts`
- Purpose: helpers for turning protobuf enum definitions in `TraceMetricV2Spec` into UI-selectable `{value,label}` options.
- Important symbols/config: `enumKeyToLabel()`, generic `getEnumOptions(...)`, and specific wrappers `getMetricUnitOptions()`, `getPolarityOptions()`, `getDimensionUniquenessOptions()`.
- Dependencies: generated `protos`.
- Integration role: centralizes enum-to-label conversion for metrics UI, filtering out reverse numeric mappings, `UNSPECIFIED`, and `LEGACY` values. `getMetricUnitOptions()` appends synthetic `CUSTOM`.
- Risks/study notes: filtering is substring-based (`includes`), so future enum keys containing excluded patterns unintentionally would also disappear. Returned `value` is the enum key string, not numeric value, matching how `MetricsNode` later indexes back into the proto enum object.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_export_modal.ts`
- Purpose: exports a metrics template as textproto and asynchronously renders per-value-column metric results from trace summarization.
- Important symbols/config: `parseMetricBundleForValue(...)`, `MetricResult`, `ResultState`, `showMetricsExportModal(...)`; helpers `getDimensionValue()` and `getMetricValue()` decode `TraceSummary` bundle rows into `DataGrid` schema/rows.
- Dependencies: Mithril, generated `protos`, modal/code snippet/spinner/tabs widgets, `DataGrid`, `traceSummarySpecToText`, `Engine.summarizeTrace`, `getStructuredQueries`, `buildEmbeddedQueryTree`.
- Integration role: builds a self-contained `TraceSummarySpec` embedding the upstream structured query tree, shows modal immediately, then updates per-column tab content as `summarizeTrace` resolves or errors. Supports one result grid per metrics value column.
- Risks/study notes: only the first `metricBundles[0]` is consumed. `Promise.race` timeout does not cancel the engine request; late results are ignored. `getMetricValue()` currently only reads `doubleValue`, so non-double metric outputs would display as `null`. Errors are replicated to every value-column tab.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_node.ts`
- Purpose: `MetricsNode` configures trace-metric template generation from an input query by partitioning available columns into dimensions and numeric value columns, plus metadata such as units/polarity/display text.
- Important symbols/config: `MetricsNodeAttrs` (`metricIdPrefix`, `valueColumns`, `dimensionConfigs`, `dimensionUniqueness`); `ValueColumnConfig`; transient `availableColumns`, expansion state, and drag/drop state. `isMetricsValueType()` allows numeric or unresolved types; `sqlTypeToDimensionType()` maps SQL types to metric dimension enums.
- Dependencies: Mithril, generated `protos`, `ColumnInfo` helpers, `NodeIssues`, shared widgets/buttons/icons, enum-option helpers, `showMetricsExportModal`, SQL type utilities, `assertUnreachable`, `classNames`.
- Integration role: `onPrevNodesUpdated()` derives `availableColumns` from upstream schema and prunes invalid/non-numeric value columns once types are known. UI supports drag/drop or select-to-add from dimensions to values, per-column metric metadata, and export via `getMetricTemplateSpec()`. `getStructuredQuery()` is a passthrough-like wrapper with `innerQueryId = primaryInput.nodeId`; the real metrics-specific artifact is `TraceMetricV2TemplateSpec`.
- Risks/study notes: validation requires non-empty `metricIdPrefix`, at least one value column, existing/numeric value columns, and non-empty `customUnit` when `unit === 'CUSTOM'`. Dimension columns are implicitly “everything not in valueColumns”, so reclassification is stateful and order-sensitive. `deserializeState()` contains migrations from older single-value and `metricId` formats, which is important for stored graph compatibility. Cloning intentionally creates a fresh partial context rather than sharing all context fields.
