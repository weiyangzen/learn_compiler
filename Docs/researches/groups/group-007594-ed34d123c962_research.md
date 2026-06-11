## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/connections_unittest.ts`
- Purpose: large regression suite for graph wiring utilities around `addConnection`, `removeConnection`, `insertNodeBetween`, `reconnectParentsToChildren`, layout undocking, and secondary-input helpers.
- Important coverage: multi-input `IntervalIntersectNode`, mixed primary/secondary nodes like `AddColumnsNode` and `FilterDuringNode`, downstream propagation via `notifyNextNodes`, deletion/reconnection semantics, root-node/layout promotion, and helper APIs like `getSecondaryInput` / `validateSecondaryInputs`.
- Dependencies: exercises concrete node classes plus `graph_utils` behaviors; uses test factories from `../testing/test_utils`, `PerfettoSqlTypes`, and `singleNodeOperation` to simulate graph/render rules.
- Integration role: this file effectively documents expected Data Explorer graph semantics, especially around preserving port indices, not reconnecting secondary providers during deletion/removal, and keeping docked-node rendering consistent after topology changes.
- Risks surfaced by tests: connection logic is stateful and easy to regress around duplicate edges, primary-input overwrites, stale downstream column state, invisible docked children after undocking/reparenting, and incorrect promotion of secondary-input providers to roots.
- Study notes: the tests reveal several intended invariants not obvious from node code alone: only primary parents propagate through deletion, secondary-port identity must survive insertion/reconnection, and layout transfer is part of correctness, not just UI polish.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/counter_to_intervals_node.ts`
- Purpose: unary query-builder node that converts counter-style rows into interval-style rows, exposing `dur`, `next_value`, and `delta_value`.
- Important symbols: `CounterToIntervalsNodeAttrs` is empty/serializable; `finalCols` passes through input columns then appends three derived columns using `PerfettoSqlTypes`; `hasRequiredColumns()` requires `id`, `ts`, `track_id`, `value`; `hasDurColumn()` rejects already-interval inputs.
- Dependencies: implements `QueryNode`; uses `StructuredQueryBuilder.withCounterIntervals`, `setValidationError`, Mithril-facing `nodeDetails`/`nodeInfo`, and `loadNodeDoc`.
- Integration role: acts as a schema-transform node between upstream tables and downstream interval-aware nodes, while query generation is delegated entirely to the structured-query builder.
- Risks: `finalCols` appends derived columns even before validation, so callers must respect `validate()` to avoid duplicate/conflicting `dur`; validation checks column names only, not exact types; `clone()` reuses the same `context`, so issue/state callbacks remain shared.
- Study notes: output schema is intentionally additive, while serialized attrs remain empty; runtime behavior is driven almost entirely by input shape and builder support for `experimentalCounterIntervals`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/counter_to_intervals_node_unittest.ts`
- Purpose: unit coverage for construction, schema expansion, validation, structured-query generation, cloning, and UI metadata of `CounterToIntervalsNode`.
- Important assertions: `finalCols` must preserve input order and add exactly `dur`, `next_value`, `delta_value`; validation fails on missing `id`/`ts`/`track_id`/`value`, existing `dur`, empty inputs, or invalid upstream nodes; `getStructuredQuery()` must populate `experimentalCounterIntervals` and use upstream `innerQueryId`.
- Dependencies: relies on `createMockNodeWithStructuredQuery`, `createColumnInfo`, and `expectValidationSuccess` helpers.
- Integration role: locks the node to the proto shape expected by the structured-query layer and verifies that the node behaves as a pure pass-through plus derived schema.
- Risks/gaps: tests validate required column presence but not mistyped columns, matching the implementation gap; they also assume builder semantics for `experimentalCounterIntervals` but do not inspect lower-level SQL generation.
- Study notes: the tests make clear that attrs are meant to survive serialization trivially and that clone semantics preserve callbacks through shared context.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/create_slices_node.ts`
- Purpose: two-input node that produces synthetic interval rows (`ts`, `dur`) from separate start/end sources, optionally deriving end timestamps from `ts + dur`.
- Important symbols: `CreateSlicesNodeAttrs` stores per-side mode/column config; `secondaryInputs` is fixed at exactly two ports named `Starts` and `Ends`; `autoSelectColumns()` picks timestamp/duration columns by type when only one candidate exists; `processInputQuery()` wraps a query with computed `ts + dur` via `withSelectColumns`.
- Dependencies: no primary input; uses `getSecondaryInput`, `columnInfoFromSqlColumn`, `StructuredQueryBuilder`, Mithril widgets, `PerfettoSqlTypes/typesEqual`, and generated `protos.PerfettoSqlStructuredQuery.ExperimentalCreateSlices`.
- Integration role: serves as a composition node that normalizes heterogeneous time representations into a canonical slice stream for downstream interval operations.
- Risks: validation checks column existence but not that user-selected columns still have timestamp/duration types; constructor defaults `startsTsColumn`/`endsTsColumn` to `'ts'`, so type-based auto-selection only triggers when callers explicitly pass empty values; computed alias names are fixed and could theoretically collide with existing columns.
- Study notes: output schema is deliberately fixed and discards source payload columns; `getStructuredQuery()` may wrap either or both inputs with synthetic select nodes identified as `${nodeId}_{starts|ends}_computed`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/create_slices_node_unittest.ts`
- Purpose: verifies constructor defaults, fixed output schema, validation rules, cloning, serialization, type-based auto-selection, and `experimentalCreateSlices` query generation.
- Important assertions: node requires exactly two sources; `finalCols` is always `[ts, dur]`; `ts_dur` mode must rewrite start/end timestamp columns to computed aliases and wrap input queries with computed `selectColumns`; cloning must drop live connections while preserving attrs.
- Dependencies: uses mock nodes/queries and helpers like `expectValidationError`, `expectValidationSuccess`, and `createMockStructuredQuery`.
- Integration role: documents the intended contract between UI configuration and query-builder output, especially the per-input mode handling and query wrapping strategy.
- Risks/gaps: tests do not enforce runtime type validation because implementation does not; they also do not cover malformed computed-expression collisions or mismatched timestamp/duration types beyond auto-selection scenarios.
- Study notes: passing `''` rather than omitting columns is the tested path for auto-selection, which matters when reading constructor defaults.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/dashboard_node.ts`
- Purpose: terminal/export node that republishes an upstream query result as a dashboard data source rather than transforming the SQL itself.
- Important symbols: `DashboardNodeAttrs.exportName`, `isDashboardNode()` type guard, runtime-only `graphId`, `publishExportedSource()`, and `resolveTableName()` which asynchronously backfills `tableName` after execution.
- Dependencies: uses `dashboardRegistry` and `DashboardDataSource`, Mithril widgets for modify/details/results panels, and `NodeIssues` for validation errors; `getStructuredQuery()` is a pure pass-through to `primaryInput`.
- Integration role: bridges query-builder graphs into a global dashboard registry, exposing name, columns, graph ownership, and a `requestExecution` callback that delegates execution/table lookup through `NodeContext`.
- Risks: exported-source lifecycle is tied to `onPrevNodesUpdated()` and export-name changes, so missed calls leave registry state stale; `graphId` is runtime-only and defaults to `''`; `requestExecution` mutates the same `source` object asynchronously, which assumes registry consumers tolerate in-place updates.
- Study notes: this node is mostly side-effectful metadata plumbing; unlike most nodes, its business value is in registry publication, not structured-query mutation.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/dashboard_node_unittest.ts`
- Purpose: validates `DashboardNode` basics plus registry publication/removal/update behavior and execution callback wiring.
- Important assertions: validation requires a valid primary input; published sources inherit columns and default names from the input; multiple `onPrevNodesUpdated()` calls overwrite instead of duplicating; `requestExecution` must call `requestNodeExecution(parentNodeId)` and optionally resolve `tableName`.
- Dependencies: relies on `dashboardRegistry` global state, mock source nodes, and connect helpers.
- Integration role: this test file is the clearest specification for how dashboard export state should evolve as upstream columns, names, or connections change.
- Risks/gaps: tests do not cover stale registry entries when nodes are destroyed without `onPrevNodesUpdated()`, nor concurrent `requestExecution` races; `graphId` behavior is effectively untested.
- Study notes: the suite confirms that export naming fallback order is `trimmed exportName -> input title -> "Unnamed export"`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_during_node.ts`
- Purpose: binary interval filter node that keeps rows from a primary interval source only during intervals from one secondary source, optionally clipping `ts`/`dur` to the overlap.
- Important symbols: `FilterDuringNodeAttrs.partitionColumns` and `clipToIntervals`; `secondaryInputs` is exactly one left port; `getCommonColumnsForPartition()` finds shared non-string/non-bytes non-`id/ts/dur` columns; `cleanupPartitionColumns()` prunes stale partition settings; `getStructuredQuery()` builds `selectColumns` differently depending on clipping.
- Dependencies: uses `StructuredQueryBuilder.withFilterToIntervals`, `notifyNextNodes`, `getCommonColumns`, Mithril widgets, and `setValidationError`; schema is pass-through from `primaryInput`.
- Integration role: this is both a query node and a config-driven UI node, coordinating upstream validation, downstream schema notifications, and proto-builder requirements around select-column ordering.
- Risks: validation only checks required column names, not exact types; `cleanupPartitionColumns()` mutates attrs and logs to `console.warn`; `onPrevNodesUpdated()` always calls `notifyNextNodes()` and `m.redraw()`, so noisy graph changes may trigger expensive cascades; select-column ordering is correctness-sensitive because C++ expects clipped `ts`/`dur` first.
- Study notes: `clipToIntervals` defaults semantically to `true`, but proto emission relies on builder/default behavior rather than explicitly setting `true`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_during_node_unittest.ts`
- Purpose: covers schema passthrough, validation, partition-column maintenance, clipping-related `selectColumns`, serialization/clone behavior, and `experimentalFilterToIntervals` query shape.
- Important assertions: primary input must provide `id/ts/dur`; secondary must provide `ts/dur`; partition columns are derived from common numeric-like columns and cleaned when inputs change; when clipping is enabled, `selectColumns` must reorder `ts`/`dur` first.
- Dependencies: uses interval-specific mock helpers and a private-method test interface to reach partition helpers.
- Integration role: codifies the invisible builder contract with the C++ backend, especially around dur filtering, clip semantics, and select-column ordering.
- Risks/gaps: tests acknowledge proto-default ambiguity for `clipToIntervals`; they do not validate real backend behavior of partitioning/clipping, only the outgoing proto structure.
- Study notes: these tests complement `connections_unittest.ts` by focusing on node-local state cleanup and structured-query correctness rather than topology changes.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_in_node.ts`
- Purpose: binary semi-join node that preserves primary rows whose `baseColumn` values appear in `matchColumn` from a secondary input.
- Important symbols: `FilterInNodeAttrs.baseColumn/matchColumn`; `matchValuesNode` getter over secondary port 0; `autoSuggestColumns()` picks the sole common column; `cleanupStaleColumns()` clears vanished selections; `getStructuredQuery()` delegates to `StructuredQueryBuilder.withFilterIn`.
- Dependencies: uses `getCommonColumns`, `notifyNextNodes`, `setValidationError`, Mithril widgets, and a single secondary input port named `Input`.
- Integration role: provides a general-purpose relationship filter without adding columns, sitting between upstream table-producing nodes and downstream consumers that expect original schema preservation.
- Risks: validation checks only column existence, not type compatibility between base/match columns; auto-suggestion only fires when exactly one shared column exists and will not help in ambiguous cases; `nodeDetails()` string assembly for differing column names appears terse and may render awkwardly.
- Study notes: like `FilterDuringNode`, this node couples UI-state cleanup with downstream notifications in `onPrevNodesUpdated()`, so connection changes are expected to mutate persisted attrs.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_in_node_unittest.ts`
- Purpose: verifies constructor state, schema passthrough, validation paths, structured-query generation, auto-suggestion, stale-column cleanup, clone, and serialization.
- Important assertions: node needs both inputs plus explicit `baseColumn` and `matchColumn`; output never includes match-side columns; `autoSuggestColumns()` only fills attrs when there is exactly one common column and must not overwrite explicit user choices.
- Dependencies: built on generic mock/connect helpers and structured-query-capable mocks.
- Integration role: documents the intended UX around column selection persistence and how topology changes should invalidate stale selections before propagating downstream.
- Risks/gaps: tests do not cover type mismatches between selected columns or downstream effects of `notifyNextNodes()`/`m.redraw()`; query assertions stop at proto field population, not execution semantics.
- Study notes: the suite shows that stale column cleanup is conservative when inputs are absent, leaving stored attrs untouched until a concrete input exists.
