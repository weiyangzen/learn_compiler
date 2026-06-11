## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/graph.ts`
- Purpose: main Mithril graph-editor component for Data Explorer query building. It turns `QueryNode` graphs plus layout state into `NodeGraph` nodes/connections, supports docking chains, selection, connection editing, labels, import/export controls, and initial auto-layout/recenter.
- Important symbols: `GraphCallbacks`/`GraphAttrs`; `LayoutMap`; `shouldShowTopPort`, `getInputLabels`, `getRootNodes`, `ensureNodeLayouts`, `buildConnections`; `handleConnect`/`handleConnectionRemove`; serializable `TextLabelData`; `Graph` component state flags (`hasPerformedInitialLayout`, `recenterRequired`, `pendingRecenter`, `previousLoadGeneration`).
- Dependencies: Mithril, shared widgets (`NodeGraph`, menus, buttons), `nodeRegistry`, `graph_utils`, `QueryNode` APIs (`nextNodes`, `primaryInput`, `secondaryInputs`, `validate`, `nodeDetails`), `NodeBox`, `createEditableTextLabels`, `getNodeHue`.
- Integration role: this is the outer orchestration layer between query-builder state and the reusable `NodeGraph` widget. It delegates persistence/state mutation upward via callbacks except for direct graph mutation in `handleConnect`, `handleConnectionRemove`, and docking logic, which modify node links in-place then redraw.
- Risks: mixed state ownership is notable: layouts/selection/labels are callback-driven, but connections mutate graph objects locally; if parent state expects immutable updates, sync bugs are possible. `attrs.nodeLayouts.delete()` in `onDock` mutates a prop directly. `handleConnectionRemove` identifies “secondary input” by value search, which can blur port-specific cases when one parent feeds multiple ports. Recenter timing is subtle and guarded against hidden canvases; regressions here likely cause redraw loops or viewport flashes.
- Study notes: docking is purely a rendering/layout concept: docked single-input successors are omitted from root rendering and represented via `next`; explicit layout presence makes a node “undocked”. Port indexing uses visual port `0` as primary input for single-input nodes and shifts secondary inputs by one.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/menu_utils.ts`
- Purpose: builds node-add menu items from registry metadata, including category grouping and hotkey glyphs.
- Important symbols: `buildMenuItems`, `getLabelWithHotkey`, `buildCategorizedMenuItems`.
- Dependencies: Mithril, `MenuItem`, `Keycap`, `nodeRegistry`, `NodeDescriptor.category`/`hotkey`.
- Integration role: shared by graph controls and node-local add menus so menu structure stays registry-driven.
- Risks: ordering is registration-order-sensitive; category grouping preserves first-seen order rather than sorting, so registry insertion order affects UI stability.
- Study notes: uncategorized items render directly; categorized items become submenus even if category has a single item.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_box.scss`
- Purpose: styling for compact graph node bodies and hover actions.
- Important configuration: `.pf-exp-node-box` base card styling, hover border/shadow, selected/invalid state modifiers, absolute-positioned `.pf-exp-node-box__actions`, reserved right padding on content, circular add button styling.
- Dependencies: imports `../common`; relies on shared CSS vars and classes like `.pf-exp-node`, `.pf-exp-node--selected`.
- Integration role: visual layer for `NodeBox` content inside `NodeGraph` nodes.
- Risks: selector mismatch appears possible near bottom: rules use `.pf-node-box` / `.pf-node-box__bottom-port` while most file uses `.pf-exp-node-box`; if no matching markup exists, bottom-port hover behavior may be dead CSS.
- Study notes: action buttons are hidden unless hovered/selected; content reserves space to avoid overlap with hover-only controls.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_box.ts`
- Purpose: renders the inner contents of a graph node: details view, add-child popup, and warning icon.
- Important symbols: `NodeBoxAttrs`, `renderWarningIcon`, `renderAddButton`, `renderDetailsView`, `NodeBox`.
- Dependencies: Mithril, shared menus/icons, `buildMenuItems`, `nodeRegistry`, `QueryNode.context.issues`, `NodeDetailsContent`.
- Integration role: plugged into `graph.ts` as each node’s `content`; keeps per-node add-menu behavior consistent with graph-level menus.
- Risks: menu section construction duplicates logic from `graph.ts` (`buildAddMenuItems`), so future menu taxonomy changes must be updated in two places.
- Study notes: warnings come from `node.context.issues.getTitle()` and only show if `hasIssues()` is true.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_config.ts`
- Purpose: utility for read-only node configs, mainly preview-style rendering such as a group’s inner graph.
- Important symbols: `getNodeHue`, `ConnectedPorts`, `buildReadOnlyNodeConfig`.
- Dependencies: `Node`/`NodePort` types from `nodegraph`, `QueryNode`, `NodeType`, `singleNodeOperation`.
- Integration role: isolates preview-node construction from `graph_utils` to avoid circular imports; recursively docks eligible single-op successors via `next`.
- Risks: secondary input rendering iterates over `qnode.secondaryInputs.connections`, so only connected secondary ports are shown; that is fine for previews but differs from editor behavior which may show one extra empty port. Color mapping is hard-coded by `NodeType`.
- Study notes: connected-port filtering is keyed as `"nodeId:portIndex"`; primary input always occupies port 0 for single-input nodes, preserving index stability for docked children.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_config_unittest.ts`
- Purpose: regression tests for read-only node preview docking and port indexing.
- Important coverage: verifies single-op child docking, docking with secondary inputs, preservation of docked child port order, and basic docking without secondary inputs.
- Dependencies: `buildReadOnlyNodeConfig`, `NodeType`, graph test helpers.
- Integration role: protects preview/group-inner-graph behavior from regressions in docking logic.
- Risks: tests are narrowly focused on `next` and input direction/length; they do not cover hue/content/output filtering or multi-child ambiguity rules.
- Study notes: test comments clarify expected contract: docked children remain docked even with secondary inputs because widget routing handles those connections.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/text_label.scss`
- Purpose: textarea styling for freeform graph labels.
- Important configuration: full-width, no border/background chrome, auto-resize-friendly, `:read-only` uses move cursor, editable mode uses text cursor.
- Dependencies: CSS only.
- Integration role: supports `createEditableTextLabels` editable labels inside the graph canvas.
- Risks: none obvious beyond standard textarea sizing/overflow tradeoffs.
- Study notes: styling assumes drag is handled externally when the textarea is readonly.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/text_label.ts`
- Purpose: turns serializable label data into `NodeGraph` labels with editable textarea content.
- Important symbols: `autoResizeTextarea`, `createEditableTextLabels`.
- Dependencies: Mithril, `Label` type from `nodegraph`.
- Integration role: bridges graph label persistence (`TextLabelData`) with interactive rendering/edit state.
- Risks: `ondblclick` adds edit mode and immediately focuses the existing target, but readonly state flips only after redraw; generally okay, but timing-sensitive. `oninput` updates text without invoking `onTextChange`; persistence happens on blur/change, so in-progress edits are not externally synchronized.
- Study notes: event propagation is intentionally stopped during editing to prevent graph drag/delete shortcuts from acting on the label.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph_utils.ts`
- Purpose: central graph traversal, mutation, docking/layout, cycle detection, grouping, and connection consistency helpers.
- Important symbols: traversal (`getAllNodes`, `getAllDownstreamNodes`, `getAllUpstreamNodes`, `findNodeById`), graph mutation (`insertNodeBetween`, `reconnectParentsToChildren`, `captureAllChildConnections`), docking/layout (`findDockedChildren`, `getEffectiveLayout`, `calculateUndockLayouts`, `applyUndockLayouts`), connection ops (`addConnection`, `removeConnection`, `validateSecondaryInputs`, `wouldCreateCycle`), grouping (`createGroupFromSelection`, `applyGroupRewiring`, `ungroupNode`).
- Dependencies: `QueryNode` structure, `singleNodeOperation`, `SecondaryInputSpec`, `GroupNode`, `Result` helpers.
- Integration role: this is the model-layer utility module used by graph rendering, builder mutations, grouping, and tests.
- Risks: many functions mutate graph objects and arrays in place; callers must understand bidirectional invariants. `addConnection` does not enforce max secondary-input cardinality itself; validation is separate. Grouping assumes exactly one output node and explicitly disallows nested groups. Traversal optionally descends into `GroupNode.innerNodes`, which changes discoverability semantics depending on `traverseGroups`.
- Study notes: connection semantics distinguish “single-input operation” nodes from pure multi-source nodes; for the former, unspecified port means primary input, while for multi-source nodes unspecified port means first free secondary slot.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph_utils_unittest.ts`
- Purpose: comprehensive unit coverage for traversal, cycle detection, docking detection, group creation/rewiring/ungrouping, and group-aware traversal.
- Important coverage: empty/single/cyclic/diamond traversal cases; upstream vs downstream directionality; docked-child identification; grouping validation errors; rewiring effects on external and outer nodes; round-trip ungroup restoration.
- Dependencies: graph utilities, concrete/source test nodes, group node, mock-node helpers, result unwrapping.
- Integration role: codifies graph invariants that editor and serializer logic depend on.
- Risks: heavy reliance on mock behavior and in-memory object identity; does not appear to test `insertNodeBetween`, `applyUndockLayouts`, or secondary-input validation directly.
- Study notes: tests document design intent that inner group nodes are discoverable via `getAllNodes` unless `traverseGroups: false`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/help.scss`
- Purpose: styles the help/landing panel and searchable table list.
- Important configuration: sticky getting-started cards, hover elevation, scrollable table list, importance chip color coding, search input extension from `.pf-exp-input`.
- Dependencies: shared CSS vars and card/search classes.
- Integration role: visual shell for `DataExplorerHelp` and `TableList`.
- Risks: sticky header plus full-height scrolling requires surrounding layout to be well-bounded; otherwise overflow behavior can be awkward.
- Study notes: importance classes map semantic levels to theme colors rather than bespoke palette.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/help.ts`
- Purpose: simple help/landing panel combining quick-start cards with `TableList`.
- Important symbols: `DataExplorerHelpAttrs`, `DataExplorerHelp`, `renderGettingStarted`.
- Dependencies: Mithril, `SqlModules`, `TableList`, `Card`/`CardStack`.
- Integration role: likely shown when no node is selected or as a side-panel onboarding view.
- Risks: local `searchQuery` state is component-owned and not persisted externally.
- Study notes: getting-started copy encodes intended workflow: add source, configure node, view results.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/join_widgets.scss`
- Purpose: styles join-related configuration UIs: dual-card selectors, previews, modal layouts, column lists, and compact condition displays.
- Important configuration: container-query-based two-column collapse at 500px, wide join modal bounds, list scrolling, monospace column/code styling, alias row layouts.
- Dependencies: imports `./common`; relies on shared theme variables and widget class names.
- Integration role: shared styling for join configuration components and join-like widgets reused by add-columns/filter-during flows.
- Risks: file contains some overlap with general node-detail join styles (`.pf-exp-join-condition`, `.pf-exp-join-equals`) that may duplicate definitions elsewhere.
- Study notes: layout choices favor dense but responsive side-by-side comparison of left/right sources.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/join_widgets.ts`
- Purpose: reusable Mithril components for join-source selection, join-condition display, and join-column inclusion/aliasing.
- Important symbols: `JoinSourceCard`, `JoinConditionSelector`, `JoinConditionDisplay`, `JoinColumnSelector` and their attrs interfaces.
- Dependencies: `ColumnInfo`, shared widgets (`OutlinedField`, `ResultsPanelEmptyState`, `ColumnSelector`, `Card`, `Checkbox`, `TextInput`), `classNames`.
- Integration role: presentation layer for join-capable nodes and related modals.
- Risks: duplicate/conflict detection is UI-only here; actual validation must exist elsewhere. `JoinConditionSelector` computes `hasValidJoin` but only uses it for CSS class, not functional enablement.
- Study notes: `JoinSourceCard` disables selecting a duplicate output column unless that column is already checked, allowing alias edits to resolve conflicts.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/legacy_connections.ts`
- Purpose: backward-compatibility adapter for old serialized graphs where secondary-input IDs lived inside node-local state instead of graph-level fields.
- Important symbols: `LegacyConnectionSpec`, `LEGACY_SECONDARY_INPUT_SPECS`, `restoreLegacySecondaryInputs`.
- Dependencies: `NodeType`, `QueryNode`, caller-provided `allNodes` map.
- Integration role: deserialization helper for migration from older save formats.
- Risks: only secondary inputs are restored here; if legacy shapes drifted beyond these known field names, restoration silently skips unknown data. It clears existing secondary connections before restoring.
- Study notes: supports three legacy patterns: sequential arrays, single named field, or multiple named fields bound to fixed ports.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/navigation_sidepanel.ts`
- Purpose: renders landing-side navigation with template actions, tutorial/example launchers, and recent graphs.
- Important symbols: `createKeyboardHandler`, `renderActionCard`, `renderListItem`, `NavigationSidePanelAttrs`, `NavigationSidePanel`.
- Dependencies: Mithril, `Card`/`CardStack`, `Icon`, `EXAMPLE_GRAPHS`, `RecentGraphsSection`.
- Integration role: entry-point UI when no node is selected; routes users into empty/smart graphs, tutorials, solutions, or recent saved graphs.
- Risks: content is conditionally hidden entirely when `selectedNode` exists, so panel behavior depends on higher-level selection state.
- Study notes: keyboard accessibility is explicitly handled for Enter/Space on card-like buttons.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_doc_loader.ts`
- Purpose: lazy-loads Markdown documentation assets for node types, caches them, and renders safe HTML via Markdown-It.
- Important symbols: configured `md`, `markdownCache`, `loadingStates`, `loadNodeDoc`, `preloadNodeDoc`, `clearNodeDocCache`.
- Dependencies: Mithril, `markdown-it`, `assetSrc`, browser `fetch`.
- Integration role: asynchronous documentation provider for node info panels.
- Risks: on fetch failure it sets state to `'error'` but also caches empty string; `loadNodeDoc` checks cache before error state, so subsequent calls render empty markdown instead of the explicit error UI. No cache eviction or request cancellation.
- Study notes: HTML is disabled in source markdown; URLs are linkified and typography replacements enabled.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_issues.ts`
- Purpose: lightweight issue container for node validation/execution problems plus warnings.
- Important symbols: `NodeIssues` fields (`queryError`, `responseError`, `dataError`, `warnings`, `executionError`), `hasIssues`, `getTitle`, `clear`, `clearExecutionError`, `setValidationError`.
- Dependencies: plain TypeScript only.
- Integration role: shared error state consumed by node rendering (`NodeBox` warning icon/tooltips) and likely execution/validation flows.
- Risks: `getTitle` joins warnings via `Error` object stringification, so formatting depends on `Error.toString()`. Duplicate license line appears in header comment but has no runtime effect.
- Study notes: `executionError` intentionally persists across `clear()` so validation refreshes do not erase execution-failure context.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_issues_unittest.ts`
- Purpose: unit tests for issue presence, title formatting, clearing behavior, and execution-error persistence.
- Important coverage: all individual issue types, mixed formatting, `clear()` vs `clearExecutionError()`, lifecycle/integration-like state transitions.
- Dependencies: `NodeIssues`.
- Integration role: locks in the distinction between validation errors and persistent execution errors.
- Risks: tests assert newline-sensitive formatting, so small presentation changes would break them.
- Study notes: no direct coverage for `setValidationError`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_panel.scss`
- Purpose: styles the right-side node panel, including header, article body, SQL-source mode, aggregation editors, and structured modify-view button/section layout.
- Important configuration: full-height flex column, scrollable `article`, code styling, hidden `.collapsed` state, sticky bottom action bar, absolute top action overlay, section dividers, comment textarea styling.
- Dependencies: imports `./common.scss`; uses shared button/editor/input variables/classes.
- Integration role: layout substrate for `NodePanel`’s info/modify/result tabs.
- Risks: mixed absolute/sticky button regions may overlap content if section spacing is insufficient; SQL-source mode assumes embedded editor fills height.
- Study notes: section content uses `container-type: inline-size`, enabling local responsive rules in child components.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_panel.ts`
- Purpose: node-inspector panel handling info/modify/result views plus automatic query analysis/execution orchestration through a shared service.
- Important symbols: `NodePanelAttrs`; `SelectedView`; `updateQuery`; button/section render helpers; `renderModifyView`; `renderContent`; component state fields like `prevSqString`, `currentQuery`, `resultTabMode`.
- Dependencies: Mithril, `AsyncLimiter`, `QueryNode`/`Query`, `isAQuery`, concrete node types (`SqlSourceNode`, `AggregationNode`), `NodeIssues`, UI widgets, `QueryExecutionService`.
- Integration role: this is the control surface for a selected node: it wires node UI edits to execution, displays generated SQL/proto, and injects view-layer actions like ungrouping.
- Risks: state is split between local `currentQuery` and `attrs.query` as “single source of truth”; fallback behavior may hide sync mistakes. `updateQuery` uses `JSON.stringify(sq.toJSON())` for change detection, which can be expensive or order-sensitive. Query processing is async and retried through `AsyncLimiter`; race handling depends heavily on `QueryExecutionService`.
- Study notes: nodes without structured queries are treated as valid no-ops if `validate()` passes; invalid/no-query nodes generate a canned diagnostic about missing multi-source inputs or invalid predecessors.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_propagation_unittest.ts`
- Purpose: regression-heavy tests for downstream schema propagation when upstream nodes rename, remove, reorder, or aggregate columns.
- Important coverage: modify-columns to aggregation propagation; long-chain propagation; mixed node-type chains; preservation/loss of checked state on rename; valid vs invalid aggregation outputs; multiple sequential edits.
- Dependencies: concrete `ModifyColumnsNode`, `AggregationNode`, test helpers.
- Integration role: documents and protects a key reactive contract: downstream nodes must refresh derived columns via `onPrevNodesUpdated`.
- Risks: these are behavior tests rather than unit-isolated tests; they assume current semantics for checked-state loss and placeholder/manual naming precedence.
- Study notes: comments explicitly call out prior regressions and expected propagation model, making this file a strong behavioral spec for schema update logic.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_registry.ts`
- Purpose: registry for node metadata, factories, deserializers, child-connection rules, and pre/post-deserialization hooks.
- Important symbols: `PreCreateContext`, `NodeFactoryContext`, `PreCreateState`, `NodeDescriptor`, `NodeRegistry`, singleton `nodeRegistry`.
- Dependencies: `QueryNode`, `NodeType`, `NodeContext`, `SqlModules`, `Trace`.
- Integration role: central catalog driving menus, creation, serialization lookup, connection validation, landing-page visibility, and deserialization lifecycle.
- Risks: registration silently overwrites existing IDs and `NodeType` mappings. Child-connection validity depends on registry IDs, not `NodeType` alone, so stale `allowedChildren` references must be validated separately.
- Study notes: `allowedChildren` has three modes: undefined uses registry default, empty array forbids children, non-empty array is explicit whitelist.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_registry_unittest.ts`
- Purpose: verifies registry CRUD behavior, allowed-children resolution, connection checks, and validation errors.
- Important coverage: overwrite behavior, optional descriptor fields, tuple listing, defaults vs per-node overrides, unregistered child blocking, validation of broken references.
- Dependencies: `NodeRegistry`, types from registry module, `NodeType`, mock `QueryNode`.
- Integration role: guards the metadata/whitelist machinery that graph menus and connection checks rely on.
- Risks: tests use simplified mock nodes and do not exercise deserialize/post-deserialize hooks.
- Study notes: connection permission is only true if the child `NodeType` can be mapped back to a registered registry ID and that ID appears in allowed children.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_styling_widgets.scss`
- Purpose: reusable styling primitives for node detail rendering.
- Important configuration: detail content wrapper, title/message/text styles, spacer, narrow input width, column-name pill, join condition row, SQL-expression block.
- Dependencies: shared CSS vars only.
- Integration role: common visual language for many node detail components and compact graph-node summaries.
- Risks: some join-condition styling overlaps with join-specific stylesheet definitions.
- Study notes: column names are rendered as monospace inline code-like chips.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_styling_widgets.ts`
- Purpose: helper render functions/components for consistent node-details UI.
- Important symbols: `NodeDetailsContent`, `NodeTitle`, `NodeDetailsMessage`, `NodeDetailsText`, `NodeDetailsSpacer`, `ColumnName`, `NarrowTextInput`.
- Dependencies: Mithril, `classNames`, shared `TextInput`.
- Integration role: convenience layer to keep node detail implementations visually uniform without repeating wrapper markup.
- Risks: thin wrappers only; primary risk is divergence if consumers bypass them and styling becomes inconsistent.
- Study notes: `NarrowTextInput` composes `TextInput` while force-appending a narrow-width class.

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_configuration_modal.ts`
- Purpose: modal UI for configuring `AddColumns` when a secondary join source is already connected.
- Important symbols: `AddColumnsConfigurationModalAttrs`, `AddColumnsConfigurationModal`.
- Dependencies: Mithril, `Callout`, `Form`/`FormSection`, `IssueList`, `OutlinedField`, `JoinSourceCard`, `ColumnInfo`.
- Integration role: specialized configuration surface that selects left/right join columns and which right-side columns to project, including aliasing and conflict reporting.
- Risks: validation is presentation-driven from callbacks (`getJoinColumnErrors`), so correctness depends on caller-supplied logic. It assumes `rightCols[index]` is stable when mapping UI callbacks back to column names.
- Study notes: the right/source card gets synthetic `checked` and `alias` state derived from `selectedColumns` plus `columnAliases`; primary/source columns are all considered checked for conflict detection.
