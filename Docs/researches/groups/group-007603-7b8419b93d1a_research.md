## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/accordion_demo.ts`
- Purpose: demo page for `Accordion`/`AccordionSection`, showing multi-section collapse/expand behavior and the `defaultOpen` option.
- Important symbols/config: `renderAccordion()`, `renderWidgetShowcase`, per-section `summary`, `defaultOpen`, and a keyed `Accordion` (`key: defaultOpen ? 'open' : 'closed'`) to force remount when the option flips.
- Dependencies/integration: Mithril view code only; depends on `../../../widgets/accordion` and the widgets-page showcase harness.
- Risks/study notes: intro text says each section manages its own `<details>` state; the remount key suggests `defaultOpen` is only applied at construction time, not as a live controlled prop.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/anchor_demo.ts`
- Purpose: demonstrates `Anchor` as an internal/external link with optional icon, inline-text embedding, and long-label overflow behavior.
- Important symbols/config: `anchor()`, `Icons.ExternalLink`, `href`, `target: '_blank'`, `showInlineWithText`, `long`.
- Dependencies/integration: uses `Anchor`, semantic icon constants, and `renderWidgetShowcase`.
- Risks/study notes: demo hardcodes external docs URL and blank-target behavior; long-text mode is useful for checking wrapping/overflow semantics of the widget.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/button_demo.ts`
- Purpose: broad feature demo and lightweight docs for `Button`, covering variants, intents, icons, loading/disabled/active states, inline placement, tooltip, and grid comparison.
- Important symbols/config: `renderButtonDemo()`, `ButtonVariant`, `Intent`, `EnumOption`, `showAsGrid`, `rounded`, `compact`, `loading`, `tooltip`; grid mode enumerates all `Intent` and `ButtonVariant` values.
- Dependencies/integration: relies on `Button`, `CodeSnippet`, shared widget-showcase helpers, and console logging for click handling.
- Risks/study notes: `label: (label ? 'Button' : undefined) as string` hints around typing friction; grid mode is good for visual QA of cross-product styling but does not verify behavior beyond render.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/button_group_demo.ts`
- Purpose: shows `ButtonGroup` both for grouped actions (`Commit` + context menu icon) and radio-style active-state selection.
- Important symbols/config: local `RadioButtonGroupDemo()` closure keeps `setting: 'yes' | 'maybe' | 'no'`; `renderButtonGroupDemo()` exposes `variant`, `disabled`, `intent`.
- Dependencies/integration: combines `Button`, `ButtonGroup`, `Stack`, `Anchor`, `CodeSnippet`, and `Intent`.
- Risks/study notes: selection state is internal to the demo closure and not externally controlled; useful for studying grouped-border rendering and active button semantics.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/callout_demo.ts`
- Purpose: demo for `Callout` banners with intent coloring, optional icon, and dismissibility.
- Important symbols/config: `renderCallout()`, `Intent`, `dismissible`, `icon`.
- Dependencies/integration: thin Mithril wrapper around `Callout` plus the showcase harness.
- Risks/study notes: content is placeholder prose only; statefulness of dismissal is delegated entirely to the widget.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/card_demo.ts`
- Purpose: demonstrates `Card` as a content container, including `interactive` mode and composition with buttons/stacked actions.
- Important symbols/config: `renderCard()`, `interactive`, nested `Stack`, `ButtonVariant.Filled`, `Intent.Primary`.
- Dependencies/integration: uses `Card`, `Button`, `Stack`, and showcase plumbing.
- Risks/study notes: the example is intentionally compositional; useful for checking hover/interactive styling and spacing inside cards.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/cardstack_demo.ts`
- Purpose: shows `CardStack` arranging multiple `Card` children with shared-edge styling in vertical or horizontal mode.
- Important symbols/config: `cardStack()`, `direction` enum (`vertical`/`horizontal`), `interactive`.
- Dependencies/integration: depends on `Card`, `CardStack`, `Switch`, and showcase utilities.
- Risks/study notes: good for testing border merging across sibling cards; uses identical child content, so layout behavior is the main point.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/charts_demo.ts`
- Purpose: large showcase for chart widgets and data loaders: static demos plus SQL-backed demos gated on `app.trace`.
- Important symbols/config: `renderCharts(app)`, `renderSQLDemos(app)`, many demo components (`LineChartDemo`, `HistogramDemo`, `SQLBarChartDemo`, etc.), helper data generators (`generateNormalData`, `seededRandom`), `toGridLines`, shared sample datasets, and many loader config types (`BarChartLoaderConfig`, `HeatmapLoaderConfig`, `SingleValueLoaderConfig`, etc.).
- Dependencies/integration: pulls from `components/widgets/charts/*`, SVG chart variants, `App`/`Trace`, SQL loader classes, and the widgets-page option system. Static demos mostly use in-memory/sample data; SQL demos construct loaders against `trace.engine` and call `loader.use(config)`.
- Integration role: this file is effectively the coverage map for Perfetto’s chart API surface, including brush-selection, select-vs-filter semantics, legend/grid options, aggregation selection, and cleanup via `loader.dispose()` in `onremove`.
- Risks: heavy use of module-level mutable sample data and closure state; many demos use `Math.random()`, so some static views are non-reproducible except where `seededRandom` is used. `SQLHeatmapDemo` calls `loader.use(config)` twice per render to extract `data` and `isPending`, which may be redundant depending on loader semantics.
- Study notes: brush handling follows a consistent pattern: in `filter` mode, selection mutates the loader/query or client-side filtered data; in `select` mode, selection is visual only. One visible inconsistency exists in `SQLSankeyDemo`: loader construction uses `utid` as `sourceColumn`, but the displayed debug text says `upid`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/checkbox_demo.ts`
- Purpose: demo for `Checkbox` in checkbox or switch variant, with label positioning, disabled state, and inline-text embedding.
- Important symbols/config: `renderCheckbox()`, `variant` enum (`checkbox`/`switch`), `label`, `labelLeft`, `showInlineText`.
- Dependencies/integration: uses `Checkbox` and the showcase helper.
- Risks/study notes: label and `labelLeft` are mutually demonstrated but not prevented from both being set by the harness.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/chip_demo.ts`
- Purpose: shows `Chip` as a compact tag with intent, icon, compact/rounded styles, disabled state, and removable behavior.
- Important symbols/config: `renderChip()`, `Intent`, `icon`, `compact`, `rounded`, `removable`.
- Dependencies/integration: composes three `Chip` instances inside a horizontal `Stack`.
- Risks/study notes: removal behavior is not wired to persistent state here; this is a render-oriented demo rather than a full state-management example.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/code_snippet_demo.ts`
- Purpose: demo for `CodeSnippet`, including syntax highlighting, wide content overflow, and optional download filename.
- Important symbols/config: `renderCodeSnippet()`, `language: 'SQL'`, `wide`, `downloadFileName`.
- Dependencies/integration: direct wrapper over `CodeSnippet` plus showcase options.
- Risks/study notes: `downloadFileName` is passed through raw; empty string behavior depends on widget implementation.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/combobox_demo.ts`
- Purpose: demonstrates `Combobox` fuzzy suggestion filtering with optional leading icon and per-item icons.
- Important symbols/config: module-level `SAMPLE_SUGGESTIONS`, module-level mutable `selectedValue`, `renderCombobox()`, `onChange`, `suggestions` accepting either strings or `{value, icon}` objects.
- Dependencies/integration: uses `Combobox` and widget-showcase utilities.
- Risks/study notes: `selectedValue` is shared across renders/page lifetime, so showcase state persists globally rather than per-instance; good example of the widget’s non-binding suggestion model.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/copyable_link_demo.ts`
- Purpose: demo for `CopyableLink`, showing URL display plus copy-to-clipboard affordance.
- Important symbols/config: `renderCopyableLink()`, `url`, `noicon`.
- Dependencies/integration: depends only on `CopyableLink` and showcase utilities.
- Risks/study notes: functionality is render-only here; clipboard/error handling is hidden inside the widget.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/cursor_tooltip_demo.ts`
- Purpose: demonstrates `CursorTooltip` following mouse hover over a region.
- Important symbols/config: local `CursorTooltipShowcase()` closure with `show` boolean toggled by `onmouseover`/`onmouseout`; `cursorTooltip()` renders it through the showcase.
- Dependencies/integration: `CursorTooltip`, Mithril, shared harness.
- Risks/study notes: hover state is mouse-only; no keyboard/touch path is shown. Useful mainly for positioning behavior.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/datagrid_demo.ts`
- Purpose: substantial `DataGrid` demo covering in-memory schema-driven data, SQL-backed schema-driven data, nested references, parameterized columns, export/error surfaces, and custom cell rendering.
- Important symbols/config: `ErrorEmulatingDataSource`, cached `SQLDataSource`, `SLICE_SQL_SCHEMA`, `SLICE_UI_SCHEMA`, `EMPLOYEE_SCHEMA`, `EMPLOYEE_DATA`, and `renderDataGrid(app)`. Notable schema features: `ref`, self-reference, `parameterized` columns, SQL `expression`, `parameterKeysQuery`, and a custom `cellRenderer` for `all_args`.
- Dependencies/integration: relies on `DataGrid`, `InMemoryDataSource`, `SQLDataSource`, schema registry types, `App`, query-result types, and the showcase/doc helpers.
- Integration role: this is both a widget demo and a reference for how UI schema and SQL schema cooperate: `SQLDataSource` uses the SQL schema to build queries/JOINs, while `DataGrid` uses UI schema for titles/types/renderers.
- Risks: module-level caches persist across page lifetime; SQL data source is created once and never refreshed if the trace changes. The error-emulation wrapper only forces row/export failures; distinct values and parameter keys still delegate through.
- Study notes: the flattened `EMPLOYEE_DATA` rows demonstrate how nested schema references map to dot-path fields. The `all_args` renderer is a concrete example of converting raw JSON-ish SQL output into a friendlier cell UI.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/drawer_panel_demo.ts`
- Purpose: showcases `DrawerPanel` in simple mode (`drawerContent`) and tabbed mode (`tabs`).
- Important symbols/config: `renderDrawerPanel()`, `DrawerTab`, `leftHandleContent`, `closable`, `onTabChange`, `onTabClose`.
- Dependencies/integration: uses `DrawerPanel`, `Button`, and the widget-showcase wrapper.
- Risks/study notes: callbacks only log to console; no persistent tab-close mutation is modeled, so it focuses on shell behavior rather than full tab lifecycle.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/editor_demo.ts`
- Purpose: demo plus minimal docs for the `Editor` widget with optional Perfetto SQL syntax highlighting and readonly/fill-height toggles.
- Important symbols/config: `EditorDemo` class component holding `state.text`, `parseAndPrintTree(text)` on every update, `key: \`${language}-${readonly}\`` to remount on option changes.
- Dependencies/integration: `Editor`, Perfetto SQL parser helper, `EnumOption`, `CodeSnippet`.
- Risks/study notes: parsing on every `onUpdate` is useful for exercising the language layer but could be noisy or expensive; `readonly` defaults to true in the demo even though docs show editable use.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/empty_state_demo.ts`
- Purpose: demo for `EmptyState` placeholder UI with optional title and child action content.
- Important symbols/config: `renderEmptyState()`, `header`, `content`, nested retry `Button`.
- Dependencies/integration: thin showcase wrapper around `EmptyState`.
- Risks/study notes: action button is illustrative only and not wired to behavior.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/form_demo.ts`
- Purpose: demonstrates `Form` composition, validation-friendly native inputs, sections, grid layout, and form-in-popup usage.
- Important symbols/config: `renderFormContent(id, options)`, `Form`, `FormLabel`, `FormSection`, `FormGrid`, submit/cancel/reset labels, `required`, `type: 'email'`, `pattern`, and `onSubmit: () => window.alert(...)`.
- Dependencies/integration: uses many widget primitives (`TextInput`, `Select`, `Checkbox`, `Switch`, `Popup`, `Button`).
- Risks/study notes: IDs are namespaced via the `id` prefix parameter to avoid collisions between inline and popup demos. Validation is left to HTML input semantics; alert-based submit handling is demo-only.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/grid_demo.ts`
- Purpose: comprehensive `Grid` demo covering flat tables, virtualization, header/cell context menus, sorting affordances, wrapping, action buttons, and tree-style indentation/chevrons.
- Important symbols/config: `renderGrid()`, `HierarchicalGridDemo`, `renderSimpleGridDemo`, `VirtualGridDemo`, `GridHeaderCell`, `GridCell`, `GridRow`, `languages` sample data, `treeDemo`, `virtualize`, `contextMenus`, `sortArrows`.
- Dependencies/integration: depends on low-level `Grid` APIs, `MenuItem`, `Button`, icons/intents, and the widget-showcase/docs helpers.
- Integration role: acts as the unopinionated-table reference, contrasting with the more structured `DataGrid`.
- Risks: many actions use `alert`, `console`, or `navigator.clipboard`; virtualization data loading is synthetic and immediate, not async. Tree expansion state is closure-local and initialized with fixed expanded nodes.
- Study notes: shows the intended split between raw vnode-based row rendering and bootstrapped cell/header components that add resizing/menu/sort/tree ergonomics.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/hotkey_demo.ts`
- Purpose: demo for platform-aware hotkey rendering.
- Important symbols/config: `renderHotkey()`, `HotkeyGlyphs`, `hotkey as Hotkey`, `spoof` platform override, `platform` enum (`auto`/`Mac`/`PC`).
- Dependencies/integration: depends on `HotkeyGlyphs`, `Hotkey` type, and showcase helpers.
- Risks/study notes: input `hotkey` is a free-form string from the options UI but cast to `Hotkey`, so type safety is compile-time only here.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/icon_demo.ts`
- Purpose: simple demo for `Icon` styling.
- Important symbols/config: `renderIcon()`, fixed `icon: 'star'`, `filled`, `intent`.
- Dependencies/integration: uses `Icon`, `Intent`, and widget-showcase helpers.
- Risks/study notes: focused purely on appearance; size selection is not exposed in this demo.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/menu_demo.ts`
- Purpose: static nested-menu demo for `Menu`, `MenuItem`, `MenuDivider`, and `MenuTitle`.
- Important symbols/config: `renderMenu()`, nested submenu construction via child `MenuItem`s, disabled item example.
- Dependencies/integration: direct use of menu widgets and showcase harness.
- Risks/study notes: no action handlers are attached, so it exercises structure/navigation more than command execution.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/middle_ellipsis_demo.ts`
- Purpose: demo for truncating long text with center ellipsis.
- Important symbols/config: `renderMiddleEllipsis()`, width controlled by `squeeze`.
- Dependencies/integration: uses `MiddleEllipsis` and shared showcase tooling.
- Risks/study notes: useful for layout testing because the same text is rendered under narrow vs wide container widths.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/modal_demo.ts`
- Purpose: shows `showModal` usage in a simple case and in a more advanced logging/dynamic-content case.
- Important symbols/config: `ModalShowcase` class with static `counter`, static `log`, static `showModalDialog(staticContent)`, nested `CounterComponent`, promise returned from `showModal`, and modal button actions including recursive modal spawning.
- Dependencies/integration: `showModal`, `Button`, `Popup`, `Icons`, docs/showcase helpers.
- Risks: imperative DOM logging via `document.getElementById('mwlogs')`; nested/re-entrant modal creation is deliberate stress behavior. Dynamic content component keeps its own closure state.
- Study notes: demonstrates that modal content can be either static vnode content or a thunk returning a component, and that close lifecycle is observable via the returned promise.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/multiselect_demo.ts`
- Purpose: demonstrates three multi-select surfaces: `MultiSelect`, `PopupMultiSelect`, and `MultiselectInput`.
- Important symbols/config: module-level `availableOptions`, mutable module-level `selectedOptions`, `MultiSelectDiff`, `repeatCheckedItemsAtTop`, `showNumSelected`, popup `position: PopupPosition.Top`.
- Dependencies/integration: uses multiselect widgets, popup positioning, semantic icons, and docs/showcase helpers.
- Risks/study notes: state is shared across all three demos by the module-level `selectedOptions`. In `MultiselectInput`, `onOptionAdd` calls `selectedOptions.filter(...)` without assigning the result, so duplicate-prevention intent is visible but ineffective.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/nodegraph_demo.ts`
- Purpose: rich interactive demo for `NodeGraph`, modeling a SQL-builder-like workflow with nodes, docking, connections, labels, multiselect, context menus, undo/redo, and stress testing.
- Important symbols/config: typed node model (`NodeData` union), `NodeGraphStore`, `NODE_CONFIGS`, factory functions (`createTableNode`, etc.), pure renderers per node type, `buildSqlFromNode`, `updateStore` with `immer.produce`, undo/redo history capped by `MAX_HISTORY_DEPTH`, selection tracking, label management, and `NodeGraphDemoAttrs`.
- Dependencies/integration: uses `NodeGraph` types/API, `uuidv4`, `Combobox`, `Checkbox`, `Select`, `TextInput`, menu/popup/button widgets, and shared docs/showcase helpers.
- Integration role: this is effectively a behavioral testbed for the nodegraph API: placement via `graphApi.findPlacementForNode`, port context menus, node docking/undocking, connection edits, invalid-node styling, selection callbacks, and label drag/resize/remove.
- Risks: significant mutable closure state outside Mithril component classes; history stores full graph snapshots and can grow large before trimming. SQL generation is illustrative only and does minimal validation. Cycles are only guarded during SQL traversal, not prevented structurally.
- Study notes: useful patterns include keeping selection outside undo history, splitting `Node` vs child-node rendering for docked chains, and using `nextId` for vertical stacking while separate `connections` handle graph edges.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/popup_demo.ts`
- Purpose: demonstrates `Popup` positioning/options, controlled mode, and nested popup usage.
- Important symbols/config: `renderPopup()`, `PopupPosition`, `closeOnEscape`, `closeOnOutsideClick`, `isContextMenu`, `positionAtCursor`, controlled `isOpen`.
- Dependencies/integration: `Popup`, `Button`, `ButtonBar`, `PopupMenu`, `MenuItem`, `Anchor`, showcase/doc helpers.
- Risks/study notes: controlled demo disables the trigger and uses only external `isOpen`; nested popup demo is useful for portal/focus-stack behavior.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/popup_menu_demo.ts`
- Purpose: shows `PopupMenu` as a triggerable menu overlay with positioning/context-menu options.
- Important symbols/config: `popupMenuDemo()`, `popupPosition`, `isContextMenu`, `positionAtCursor`, right icon `Icons.ContextMenu`.
- Dependencies/integration: `PopupMenu`, `Button`, nested `MenuItem`s, `MenuDivider`, `PopupPosition`.
- Risks/study notes: structurally similar to `menu_demo`, but the integration point here is popup anchoring and trigger behavior.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/portal_demo.ts`
- Purpose: minimal demo of `Portal` rendering outside normal DOM flow, with positioning/z-index toggles.
- Important symbols/config: `PortalButton()` closure with `portalOpen`, attrs `zIndex`, `absolute`, `top`, and portal `style`.
- Dependencies/integration: `Portal`, `Button`, showcase harness.
- Risks/study notes: a clean example of imperative overlay placement knobs; state is local to the component closure and toggled by button press.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/radio_group_demo.ts`
- Purpose: demo for `RadioGroup` segmented-control style choices.
- Important symbols/config: `radioGroup()`, `RadioGroup.Button`, `fillWidth`, `Intent`, `icons`, `showInlineText`.
- Dependencies/integration: uses `RadioGroup`, `Intent`, showcase helpers.
- Risks/study notes: demo is mostly visual; selected value/state handling is left to the widget/default behavior rather than demonstrated explicitly.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/resize_handle_demo.ts`
- Purpose: interactive docs for `ResizeHandle` in vertical and horizontal orientations.
- Important symbols/config: `ResizeHandleDemo` class state (`verticalHeight`, `horizontalWidth`), `direction`, `onResize(deltaPx)`, min-clamping with `Math.max`.
- Dependencies/integration: `ResizeHandle`, `CodeSnippet`, Mithril class component.
- Risks/study notes: explicit `m.redraw()` shows the widget likely emits raw drag deltas rather than managing container layout itself; good reference for host-managed panel sizing.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/select_demo.ts`
- Purpose: basic `Select` demo with disabled toggle.
- Important symbols/config: `renderSelect()`, native option children.
- Dependencies/integration: `Select` plus showcase helpers.
- Risks/study notes: intentionally minimal; no controlled value or validation example.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/spinner_demo.ts`
- Purpose: demo for `Spinner` sizing and optional easing behavior.
- Important symbols/config: `renderSpinner()`, font-size wrapper, `easing`, preset font-size enum.
- Dependencies/integration: `Spinner`, `EnumOption`, showcase utilities.
- Risks/study notes: spinner size is driven by inherited font size rather than explicit width/height props.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/split_panel_demo.ts`
- Purpose: demo for `SplitPanel` across horizontal/vertical layouts, percent-vs-pixel sizing, and which side is controlled.
- Important symbols/config: module-level `splitValue`, `renderSplitPanel()`, `direction`, `split: {pixels}|{percent}`, `controlledPanel`, `minSize`, `onResize`.
- Dependencies/integration: `SplitPanel`, `EnumOption`, widget-showcase utilities.
- Risks/study notes: `splitValue` is global across demo instances/options, so state persists when toggles change. The `key` forces remount when layout mode changes.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/switch_demo.ts`
- Purpose: demo for `Switch` with label placement, disabled state, and inline embedding.
- Important symbols/config: `renderSwitch()`, `label`, `labelLeft`, `showInlineText`.
- Dependencies/integration: `Switch` and shared showcase harness.
- Risks/study notes: like the checkbox demo, this is presentation-focused and delegates checked-state behavior to the widget.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tabs_demo.ts`
- Purpose: showcase for `Tabs` with close buttons, new-tab button, icons, renaming, reordering, per-tab menu items, and optional right-side content.
- Important symbols/config: `TabEntry`, module-level `tabEntries` and `activeTabKey`, `TabsTab`, `shortUuid()`, handlers `onTabChange`, `onTabClose`, `onTabRename`, `onTabReorder`, `onNewTab`.
- Dependencies/integration: `Tabs`, `Button`, `MenuItem`, semantic icons, showcase helper.
- Risks: module-level mutable tab state persists across rerenders and probably across page revisits. Close/reorder/rename mutate the shared array in place.
- Study notes: good reference for controlled-tab APIs and richer tab-handle features; content is gated per active tab by the underlying widget.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tabstrip_demo.ts`
- Purpose: legacy demo for `TabStrip`, explicitly marked deprecated in favor of `Tabs`.
- Important symbols/config: module-level `currentTab`, `Callout` with `Intent.Warning`, `onTabChange`.
- Dependencies/integration: `TabStrip`, `Anchor`, `Callout`, showcase helpers.
- Risks/study notes: important as migration context only; the warning text documents the feature gap relative to `Tabs`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tag_input_demo.ts`
- Purpose: demo for `TagInput` add/remove behavior with optional left icon.
- Important symbols/config: local `TagInputDemo()` closure with `tags` array and `tagInputValue`, handlers `onTagAdd`, `onChange`, `onTagRemove`.
- Dependencies/integration: `TagInput` and showcase utilities.
- Risks/study notes: tags are mutable closure state, so the component itself owns the collection. This is a better behavioral example than many purely visual demos.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/text_input_demo.ts`
- Purpose: basic `TextInput` demo with placeholder, disabled state, and left icon.
- Important symbols/config: `renderTextInput()`, `placeholder`, `leftIcon`.
- Dependencies/integration: `TextInput` plus showcase harness.
- Risks/study notes: no validation or controlled value example here; it focuses on standard chrome/states.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/text_paragraph_demo.ts`
- Purpose: demo for `TextParagraph` whitespace handling and `MultiParagraphText` composition.
- Important symbols/config: `compressSpace`, `MultiParagraphText`, `renderDocSection`.
- Dependencies/integration: text-paragraph widgets plus showcase/doc helpers.
- Risks/study notes: useful for studying formatting preservation vs normalized wrapping; content is static lorem text.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tooltip_demo.ts`
- Purpose: demo for hover-triggered `Tooltip` positioning and decoration.
- Important symbols/config: `renderTooltip()`, `PopupPosition`, `showArrow`, `offset`, `edgeOffset`, `trigger: m(Icon, {icon: 'Warning'})`.
- Dependencies/integration: `Tooltip`, `Icon`, popup-position enum, showcase helpers.
- Risks/study notes: icon name casing (`'Warning'`) is notable because many other demos use lowercase material names; correctness depends on `Icon` implementation accepting that form.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/track_shell_demo.ts`
- Purpose: demo for `TrackShell` title/subtitle shell, optional buttons/chips, collapsibility, summary/highlight/error states, and multi-track stacking.
- Important symbols/config: `renderTrackShell()`, option destructuring (`buttons`, `chips`, `multipleTracks`, `error`), helper button/chip generators, `error: new Error(...)`.
- Dependencies/integration: `TrackShell`, `Button`, showcase helper.
- Risks/study notes: error state is injected as an actual `Error` object, implying the widget renders error affordances from exception-like input rather than boolean flags.

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tree_demo.ts`
- Purpose: showcase for hierarchical `Tree`, nested `TreeNode`, `LazyTreeNode`, summaries, icons, popup-menu embedding, dynamic loading, and recursive lazy expansion.
- Important symbols/config: `recursiveTreeNode()`, `renderTree()`, `fetchData` async loaders, `unloadOnCollapse`, embedded `PopupMenu` on a SQL row, and mixed plain text/vnode `right` content.
- Dependencies/integration: `Tree`, `TreeNode`, `LazyTreeNode`, `PopupMenu`, `MenuItem`, `Anchor`, `PopupPosition`, icons, showcase harness.
- Risks: recursive lazy node generation can grow indefinitely by design; async loaders use artificial delay and no explicit error path. Good for stressing expand/collapse and lazy-mount behavior.
- Study notes: this file shows the widget is intended for heterogeneous row content, not just simple text trees.
