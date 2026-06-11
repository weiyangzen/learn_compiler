## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_registry_unittest.ts`
- Purpose: unit coverage for `dashboard_registry` behaviors around exported-source storage, dashboard item validation, brush-filter parsing, chart/divider dependency rules, and grid placement/collision helpers.
- Important symbols: local factories `makeSource`, `makeChartItem`, `makeLabelItem`, `makeDividerItem`; constants under test include `DEFAULT_COL_SPAN`, `DEFAULT_ROW_SPAN`, `GRID_COLUMNS`; APIs under test include `dashboardRegistry`, `validateDashboardItems`, `parseBrushFilters`, `getDriversOf`, `getConsumersOf`, `isDriverChart`, `checkOverlap`, `findNonOverlappingPosition`.
- Dependencies: Jest-style `describe/test/expect`; `PerfettoSqlType` is only used to synthesize source-column metadata for registry tests.
- Integration role: documents the expected semantics of divider-based dashboard filter propagation. Tests define the contract that charts above a divider drive charts below it, and that exported sources are keyed and filtered by `graphId`.
- Risks/gaps: tests emphasize happy-path and rejection behavior, but do not show persistence-roundtrip coverage or ordering edge cases when multiple items share rows/cols. Divider logic is row-based only in tests; no assertions cover ambiguous same-row placements.
- Study notes: this file is the clearest spec for registry behavior without opening implementation. The comments around “stacked dividers” are especially useful because they explain intended brush-filter ownership.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/data_explorer.ts`
- Purpose: main Mithril component for the Data Explorer UI, combining graph-builder tabs, per-tab services, nested dashboard subtabs, keyboard shortcuts, history, import/export, and dashboard persistence callbacks.
- Important symbols: state types `DashboardTabState`, `DataExplorerTab`, `DataExplorerState`; component class `DataExplorer`; service cache `tabServices`; tab-scoped updater pattern `makeOnStateUpdate`; keyboard handlers `handleKeyDown`, `handleUndo`, `handleRedo`; dashboard helpers `addDashboard`, `removeDashboard`, `getDashboardSources`.
- Dependencies: Mithril UI (`m`), tab/button/menu/modal widgets, `SqlModulesPlugin`, graph I/O functions from `graph_io`, graph mutation helpers from `node_crud_operations` and `graph_utils`, `HistoryManager`, `QueryExecutionService`, `CleanupManager`, clipboard helpers, dashboard registry, and `Dashboard`/`Builder` child components.
- Integration role: central coordinator between persisted tab state owned by the plugin and live graph/dashboard interactions. It wires per-tab cleanup/history/query execution into the builder, republishes `graphId` into dashboard nodes, and feeds dashboard views with sources retrieved from `dashboardRegistry`.
- Risks: several mutations happen directly on `tab`/`dashboard` objects (`push`, `splice`, property assignment) before calling redraw/save hooks; correctness depends on Mithril redraws and external debounced persistence rather than immutable state discipline. Keyboard routing uses cached `activeNodeCrudDeps`/`activeGraphIODeps`, so inactive/initial states depend on correct render timing.
- Study notes: the `renderTabContent` path is the core execution path. The comment about using `makeOnStateUpdate(tab.id)` to avoid async cross-tab races is important for understanding why updates are tab-bound instead of using only the active tab pointer.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/data_explorer_tabs_storage.ts`
- Purpose: localStorage persistence layer for multi-tab Data Explorer state plus helpers for naming tabs, creating empty state, and serializing/deserializing per-tab dashboards.
- Important symbols: storage key `perfettoDataExplorerTabs`; Zod schemas `PERSISTED_DATA_EXPLORER_TAB_SCHEMA`, `PERSISTED_DASHBOARD_SCHEMA`, `PERSISTED_DATA_EXPLORER_TABS_STATE_SCHEMA`; singleton `dataExplorerTabsStorage`; helpers `createNewTabName`, `createEmptyState`, `serializeDashboardsForTab`, `deserializeDashboardsForTab`, `serializeAllDashboards`.
- Dependencies: `zod` for schema validation, `shortUuid` for fallback dashboard creation, `serializeState` for graph JSON, and dashboard-registry helpers `serializeDashboardItems`, `validateDashboardItems`, `parseBrushFilters`.
- Integration role: bridges live `DataExplorerTab` objects to a flat persisted model where graphs and dashboards are stored separately and dashboards point back to `graphTabId`. This format is reused by the main plugin when rehydrating tabs.
- Risks: `brushFilters` serialization converts `bigint` to `Number`, which can silently lose precision. Empty dashboards are still serialized as entries with empty arrays/maps, so storage size may grow with many tabs. Validation is forgiving: invalid dashboard items/filters degrade to empty arrays/maps rather than surfacing corruption.
- Study notes: schema comments show backward-compat intent. The flat `dashboards` array is the key structural change versus older per-tab-only persistence.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/datagrid_node_creation.ts`
- Purpose: utility layer for turning datagrid interactions into graph mutations, specifically filter insertion and joinid-driven column expansion.
- Important symbols: `DatagridNodeCreationDeps`; helpers `setFiltersOnNode`, `parseJoinidColumnField`, `findMatchingAddColumnsNode`; exported mutators `addFilter` and `addColumnFromJoinid`.
- Dependencies: graph/node abstractions (`QueryNode`, `NodeType`, `FilterNode`, `AddColumnsNode`), node action creation, `nodeRegistry`, graph rewiring helpers `insertNodeBetween`, `addConnection`, `removeConnection`, and datagrid `Column`/`UIFilter` types.
- Integration role: called from `DataExplorer` callbacks (`onFilterAdd`, `onColumnAdd`) so UI actions can reuse existing adjacent filter/add-columns nodes when possible, or insert new nodes atomically into the graph.
- Risks: `addColumnFromJoinid` mutates graph structure before all failure points are checked. If the `'table'` descriptor or target SQL table is missing, the new `AddColumnsNode` may already be inserted, leaving a partially configured graph. Duplicate-column detection is based only on current `sourceNode.finalCols`, so aliasing or downstream schema changes are not considered.
- Study notes: `parseJoinidColumnField` treats only the first `.` as a separator, so dotted target field names are preserved. `addFilter` intentionally batches graph mutation plus filter initialization into one state update to keep undo history atomic.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/datagrid_node_creation_unittest.ts`
- Purpose: unit tests for joinid parsing, reuse detection for `AddColumnsNode`, and filter-node insertion/update behavior from datagrid actions.
- Important symbols: coverage centers on `parseJoinidColumnField`, `findMatchingAddColumnsNode`, and `addFilter`; helper `createJoinidColumn`; mocked `DatagridNodeCreationDeps`.
- Dependencies: test scaffolding from `query_builder/testing/test_utils` (`createMockNode`, `createColumnInfo`, `connectNodes`), concrete node classes `FilterNode` and `AddColumnsNode`, plus lightweight fake `Trace`/`SqlModules`.
- Integration role: codifies the intended graph-edit semantics without invoking the full UI. In particular it verifies when the code reuses an existing filter child versus inserting a new filter between nodes.
- Risks/gaps: there is no direct test coverage for `addColumnFromJoinid`, which is the more failure-prone branch because it touches node registry, SQL table lookup, and secondary-input wiring. State assertions mostly count updates/nodes and do not inspect full graph/root-node consistency.
- Study notes: these tests reinforce that “single state update per logical operation” is a design goal, aligning with history-manager expectations elsewhere in the feature.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/example_graphs.ts`
- Purpose: static manifest of bundled example graphs for the UI.
- Important symbols: interface `ExampleGraph`; exported constant `EXAMPLE_GRAPHS` with `name`, `description`, `jsonPath`.
- Dependencies: none beyond TypeScript typing.
- Integration role: data source for the examples modal and any other UI that needs a curated list of built-in sample graphs.
- Risks: `jsonPath` values are stringly typed asset paths; there is no visible validation that the referenced files exist. One description string has a trailing space, suggesting the list is maintained manually.
- Study notes: the manifest is intentionally small and human-curated rather than discovered dynamically.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/examples_modal.ts`
- Purpose: modal dialog that displays clickable cards for built-in example graphs and resolves a promise with the selected example.
- Important symbols: exported `showExamplesModal`; internal `handleExampleClick`.
- Dependencies: Mithril, modal helpers `showModal`/`closeModal`, data from `EXAMPLE_GRAPHS`, and UI widgets `Card` and `Icon`.
- Integration role: thin UI wrapper around the static examples manifest. It presents example selection as an async promise, making it easy for callers to await user choice.
- Risks: both card click and modal close resolve the same promise path; correctness depends on modal framework behavior not triggering duplicate resolution side effects. Accessibility support exists (`role`, `tabindex`, keyboard handlers), but focus management is delegated to the modal system.
- Study notes: useful pattern example for promise-based modal selection in this codebase.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/graph_io.ts`
- Purpose: graph/tab import-export and template-loading layer, including file handling, fetch-based example loading, generated starter graphs, and whole-tab serialization with dashboards.
- Important symbols: `GraphIODeps`; loaders `confirmAndFinalizeCurrentGraph`, `loadGraphFromJson`, `loadGraphFromPath`, `createDataExplorerGraph`; import/export APIs `exportGraph`, `importGraph`, `exportTab`, `importTab`; tab-export types `SerializedTabExport`, `deserializeDashboardsFromExport`, `isSerializedTabExport`.
- Dependencies: Mithril for modal content, `assetSrc`, modal helpers, `serializeState`/`deserializeState`, `downloadJsonFile`, `nodeRegistry`, `SlicesSourceNode`, recent-graph storage, pbtxt import, dashboard serialization/parsing helpers, and `SqlModules` table availability checks.
- Integration role: this is the boundary between in-memory graph state and external representations. `DataExplorer` uses it for shortcuts and buttons; the plugin uses compatible dashboard serialization helpers for persistent storage.
- Risks: `loadGraphFromJson` always cleans existing nodes before deserializing, so deserialize failures after cleanup could leave the current tab emptied unless caller protection exists elsewhere. `createDataExplorerGraph` performs layout heuristics inline with several magic numbers and no stable ordering guarantee beyond `sqlModules.listTables()`. `importTab` accepts plain graph JSON for backward compatibility, so malformed “tab exports” may quietly fall back to graph import.
- Study notes: `createDataExplorerGraph` is effectively a generated starter workspace: core tables on the left, slice/high-importance sources on the right, plus labels. The dashboard export format is versioned independently (`version: 1`) from permalink storage.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/help_modal.ts`
- Purpose: renders the Data Explorer help modal listing keyboard and interaction shortcuts, including dynamically discovered source-node hotkeys.
- Important symbols: `showHelp`, `getNodeCreationEntries`, `getHelpSections`, `HelpContent`.
- Dependencies: Mithril, shared SCSS, hotkey widgets `HotkeyGlyphs`/`Keycap`, modal system, and `nodeRegistry`.
- Integration role: invoked from `DataExplorer.handleKeyDown` on `?`; it centralizes user-facing documentation for current node-creation bindings and general canvas operations.
- Risks: import/export help says `I`/`E`, which matches current key handling only when no node is selected and focus is on the component; if shortcut rules change elsewhere this modal can drift out of sync. Table rows are built without explicit `<tbody>`.
- Study notes: the dynamic `nodeRegistry.list()` scan means source-node hotkeys shown here reflect runtime registry contents, unlike the hard-coded other sections.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/history_manager.ts`
- Purpose: undo/redo manager for Data Explorer graph state using JSON snapshots.
- Important symbols: `MAX_HISTORY_SIZE = 10`; class `HistoryManager`; methods `pushState`, `undo`, `redo`, `canUndo`, `canRedo`, `clear`; internal comparison helper `serializeForComparison`.
- Dependencies: `serializeState`/`deserializeState`, plus `Trace` and `SqlModules` needed to rebuild live nodes from serialized snapshots.
- Integration role: instantiated per tab inside `DataExplorer.renderTabContent` and wrapped around tab state updates so meaningful graph changes become undo points.
- Risks: history entries store full serialized graphs, which can be expensive for large graphs. Equality suppression ignores `nodeLayouts` and `selectedNodes` only; label movement is still treated as meaningful history because labels remain serialized. `clear()` resets arrays/index but leaves `lastSerializedState` intact, so the next `pushState` after clear may still compare against stale content.
- Study notes: undo/redo is intentionally graph-structure focused, not canvas-navigation focused. The implementation depends on callers grouping related mutations into a single state update.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/history_manager_unittest.ts`
- Purpose: regression and behavior tests for `HistoryManager`, covering node additions, connection edits, property mutations, deletion flows, redo semantics, size limits, and atomic undo-point expectations.
- Important symbols: repeated construction of `TableSourceNode`, `AggregationNode`, `FilterNode`; direct graph mutation with `addConnection`/`removeConnection`; explicit “Regression Tests for handleFilterAdd Bug”.
- Dependencies: concrete node classes, `registerCoreNodes()`, fake `Trace`/`SqlModules`, `PerfettoSqlType`, `ColumnInfo`, and `UIFilter`.
- Integration role: defines which graph mutations should be restorable through serialization/deserialization. It also documents that some values are normalized during deserialize, e.g. numeric strings becoming numbers.
- Risks/gaps: tests use direct node mutation before `pushState`, so they validate the snapshot engine more than the UI call sites. They do not cover label history, grouped nodes, dashboards, or multi-tab interactions.
- Study notes: the atomic-operation regression test is important context for `datagrid_node_creation.addFilter` and other mutators that try to combine multiple graph changes under one history entry.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/index.ts`
- Purpose: Perfetto plugin entrypoint for Data Explorer. Owns tab state, persistence, permalink integration, page registration, sidebar/menu wiring, and the “Move selection to Data Explorer” command.
- Important symbols: `STORE_VERSION = 2`; persisted type `DataExplorerPersistedState`; plugin class `dev.perfetto.DataExplorer`; tab handlers `handleTabAdd/Close/Change/Rename/Reorder/AddWithState`; persistence helpers `mountPermalinkStore`, `saveToPermalinkStore`, `hydrateTabs`, `tryLoadState`, `loadStateFromSources`.
- Dependencies: Mithril redraw, plugin APIs (`PerfettoPlugin`, `Trace`, `Store`), debounce utility, `SqlModulesPlugin`, `QueryPagePlugin`, `DataExplorer` component, graph serialization/deserialization, recent-graph storage, dashboard registry, dashboard/tab storage helpers, and query-node utilities like `getAllNodes` / `isDashboardNode`.
- Integration role: top-level orchestrator. It decides state-source precedence (permalink, then localStorage, then recent-graph legacy, then empty tab), passes callbacks into `DataExplorer`, and ensures dashboard nodes are stamped with tab `graphId` after hydration so exported sources are correctly namespaced.
- Risks: persistence logic is split across localStorage, permalink store, and recent-graph legacy storage, so subtle divergence is possible. `onDashboardStateChange` only schedules saves; dashboard mutations themselves are not routed through `makeOnStateUpdate`, so graph history and recent-graph behavior intentionally exclude dashboard-only edits. `trace.trash.defer(() => dashboardRegistry.clear())` implies global registry state is shared across plugin lifetime.
- Study notes: `hydrateTabs` contains an important post-deserialize repair step for dashboard nodes because `graphId` is not embedded in raw graph JSON. The lazy `tryLoadState` waits on SQL modules before deserializing, which explains why page render may initially show a loading state.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/json_handler.ts`
- Purpose: canonical serializer/deserializer for Data Explorer graph state, including node graph topology, node attrs, layout/labels, backward-compat migrations, and JSON export/download helpers.
- Important symbols: serialized types `SerializedNode`, `SerializedGraph`; helpers `serializeNode`, `normalizeLayoutCoordinates`, `legacyDeserializeType`, `migrateColumnList`, `migrateNodeState`, `createNodeInstance`; main APIs `serializeState`, `deserializeState`, `downloadJsonFile`, `exportStateAsJson`, `importStateFromJson`.
- Dependencies: graph/node core (`QueryNode`, `NodeType`, `ensureCounterAbove`, `getAllNodesUtil`, `nodeRegistry`, `restoreLegacySecondaryInputs`), SQL-type parsing (`parsePerfettoSqlTypeFromString`), and runtime dependencies `Trace`/`SqlModules`.
- Integration role: foundational persistence mechanism reused by history snapshots, file import/export, tab duplication, localStorage/permalink persistence, and graph loading. It also embeds migration logic so old saved graphs can still hydrate against current node schemas.
- Risks: serialization stores raw `node.attrs`, so node classes must keep attrs JSON-safe except for special-cased `_trace` and `bigint`. `bigint` values are stringified during `serializeState`, but other code paths sometimes coerce them to `Number`, so type consistency across persistence surfaces may vary. Deserialization trusts node descriptors heavily; malformed but shape-valid node state can still fail later in node-specific hooks.
- Study notes: connection restoration is deliberately graph-level now (`primaryInputId`, `secondaryInputIds`, `innerNodeIds`) with fallbacks for legacy per-node fields. The two-phase `postDeserialize` / `postDeserializeLate` pass is central to restoring nodes whose derived state depends on other nodes already being fully reconstructed.
