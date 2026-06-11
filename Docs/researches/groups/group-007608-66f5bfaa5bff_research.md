## `sources/perfetto/ui/src/widgets/multiselect.ts`
- Purpose: controlled Mithril multi-select list with search, bulk select/clear actions, and optional popup wrapper via `PopupMultiSelect`.
- Key symbols: `MultiSelectOption`/`MultiSelectDiff` define the external data contract; `MultiSelectAttrs` controls behaviors like `repeatCheckedItemsAtTop`, `showSelectAllButton`, `fixedSize`; `PopupMultiSelectAttrs` adds button/popup concerns.
- Dependencies/integration: composes `TextInput`, `Checkbox`, `Button`, `EmptyState`, `Popup`, and semantic `Icons`; `onChange` emits diffs only, so parent state owns truth.
- Risks/study notes: `searchText` is internal component state, so search is not externally controllable/persisted; `validateOptions()` throws on duplicate IDs at render time; filtering/search uses `name` only even if a richer `label` is rendered, so display/search can diverge.

## `sources/perfetto/ui/src/widgets/multiselect_input.scss`
- Purpose: visual shell for an input-driven multi-select with chips and a popup list.
- Key styling: root uses flex-wrap chip layout, border/focus states, and `__popup`/`__scroller`/`__option-row` sub-elements; `__option-row--selected` highlights keyboard-hovered option.
- Integration: meant to pair directly with `multiselect_input.ts` BEM class names.
- Risks/study notes: popup height is hard-capped at `300px`; selected-row styling depends on a transparent `color_active()` mix, so theme behavior matters.

## `sources/perfetto/ui/src/widgets/multiselect_input.ts`
- Purpose: autocomplete-style multi-select where selected values render as removable `Chip`s and the popup is tied to input focus.
- Key symbols: `Option {key,label}`; `MultiselectInputAttrs` is fully controlled for selected keys via `selectedOptions`, `onOptionAdd`, `onOptionRemove`; internal state tracks `currentTextValue`, `selectedItemIndex`, `popupIsOpen`.
- Dependencies/integration: uses controlled `Popup` (`isOpen`, `closeOnEscape=false`, `closeOnOutsideClick=false`), `Stack` for chip layout, `Icon`/`Chip`/`EmptyState`; `onmousedown.preventDefault()` inside popup preserves input focus.
- Risks/study notes: selected option lookup is `options.find(...)` per chip render; `selectedItemIndex` is only reset on input change, so option list mutations can stale the highlight; closing depends on blur, so any focus-management changes in children could affect popup lifetime.

## `sources/perfetto/ui/src/widgets/nodegraph.scss`
- Purpose: full presentation layer for the node-graph canvas, nodes, ports, connections, labels, docking, selection, and controls.
- Key styling/config: `.pf-canvas` sets grab/pan behavior and dot-grid background; `.pf-node-wrapper` handles positioned chains and dragging transitions; `.pf-port`, `.pf-connection`, `.pf-selection-rect`, `.pf-label` encode interaction states.
- Integration: tightly coupled to DOM classes emitted by `nodegraph.ts`, including inline CSS vars like `--pf-node-hue`.
- Risks/study notes: many visual states depend on exact class combinations (`pf-invalid`, `pf-dock-target`, `pf-docked-child`); selector `[style*="--pf-node-hue"]` is fragile but intentionally used to gate hue styling.

## `sources/perfetto/ui/src/widgets/nodegraph.ts`
- Purpose: interactive node-graph widget with dragging, panning/zooming, connection drawing, docking chains, labels, selection rectangle, auto-layout, and public imperative API.
- Key symbols: data model types `Node`, `DockedNode`, `Connection`, `Label`, `NodePort`; `CanvasState` holds transient interaction state; `NodeGraphApi` exposes `autoLayout`, `recenter`, `findPlacementForNode`, `panBy`, `zoomBy`, `resetZoom`.
- Dependencies/integration: Mithril component factory plus imperative DOM/SVG work; uses `Button`, `PopupMenu`, `Icon`, `classNames`, `assertExists`, `shortUuid`; relies heavily on DOM measurements (`getBoundingClientRect`) and scoped queries under `canvasElement`.
- Important implementation: `renderConnections()` imperatively mounts SVG paths and unique arrowhead markers; dragging is batched via temp position maps and callbacks only on pointer-up; docking/undocking chain behavior is encoded in `next`, `canDockTop`, `canDockBottom`.
- Risks/study notes: behavior is DOM-measurement-driven, so hidden/offscreen rendering or layout changes can affect hit testing/autofit; `findPlacementForNodeApi` renders temporary DOM to measure size; selection/deletion mixes nodes and labels in one ID namespace, so collisions would be problematic; no visible tests here for the dense interaction matrix.

## `sources/perfetto/ui/src/widgets/overlay_container.scss`
- Purpose: minimal styling hook for overlay hosts.
- Key styling: only modifier is `&--fill-height { height: 100%; }`.
- Integration: used by `Portal`/`Popup`/`Tooltip` mounting logic as a container boundary.
- Risks/study notes: this file exists mainly to create a recognizable `.pf-overlay-container` anchor rather than to provide layout sophistication.

## `sources/perfetto/ui/src/widgets/overlay_container.ts`
- Purpose: thin wrapper that marks a subtree as an overlay mounting container and can optionally fill vertical space.
- Key symbols: `OverlayContainerAttrs.fillHeight`.
- Dependencies/integration: only depends on Mithril and `classNames`; `Popup` and `Tooltip` search for `.pf-overlay-container` during portal mounting.
- Risks/study notes: no behavior beyond class emission; correctness matters because overlay placement code treats this class as a mounting boundary.

## `sources/perfetto/ui/src/widgets/popper_utils.ts`
- Purpose: type-only extension point for Popper modifiers used by popup/tooltip code.
- Key symbols: `CustomModifier` unions custom `'sameWidth'` and `'hideOnInvisible'`; `ExtendedModifiers` combines them with Popper’s `StrictModifiers`.
- Dependencies/integration: imported by `popup.ts` and `tooltip.ts` to make `createPopper` option typing accept local modifiers.
- Risks/study notes: runtime behavior is elsewhere; if modifier names diverge from implementations, TypeScript will not protect runtime semantics.

## `sources/perfetto/ui/src/widgets/popup.scss`
- Purpose: base popup/portal skin, including portal positioning, popup frame, and arrow geometry.
- Key styling/config: `.pf-popup-portal` is absolutely positioned at top of page with `z-index: 10`; `.pf-popup` sets default max width and panel styling; arrow sides are keyed off `data-popper-placement`.
- Integration: shared by `Popup` and reused by `Tooltip`.
- Risks/study notes: top-level `width: 100%` and `top: 0` are explicit hacks to avoid layout judder and zero-width issues; arrow positioning assumes Popper placement attributes.

## `sources/perfetto/ui/src/widgets/popup.ts`
- Purpose: general popup/portal component with controlled and uncontrolled modes, context-menu mode, cursor-relative positioning, grouping semantics, and Popper integration.
- Key symbols: `PopupPosition` enum mirrors Popper placements; `PopupAttrs` exposes control over closing, matching width, offsets, grouping, context menus, and mount callbacks; static classes `POPUP_GROUP_CLASS` and `DISMISS_POPUP_GROUP_CLASS` drive nested-close behavior.
- Dependencies/integration: uses `Portal`, Popper `createPopper`, DOM helpers `findRef`/`isOrContains`/`toHTMLElement`, `assertExists`, `ExtendedModifiers`; `PopupMultiSelect`, menus, and other widgets build on it.
- Important implementation: uncontrolled mode rewrites trigger click/contextmenu handlers; `createOrUpdatePopper()` installs custom `sameWidth` and `hideOnInvisible` modifiers and supports virtual cursor anchors.
- Risks/study notes: `renderTrigger()` mutates `trigger.attrs`, which is convenient but intrusive; controlled mode requires caller-managed open/close logic; document-level listeners are installed per open popup; visibility fallback logic uses viewport containment and may differ from true CSS visibility semantics.

## `sources/perfetto/ui/src/widgets/portal.ts`
- Purpose: generic Mithril portal that mounts children into a detached DOM node outside normal hierarchy.
- Key symbols: `PortalAttrs` lifecycle hooks (`onBeforeContentMount`, `onContentMount`, `onContentUpdate`, `onContentUnmount`) and optional `className`/`style`; `MountOptions.container` selects mount target.
- Dependencies/integration: foundational primitive for `Popup` and `Tooltip`; internally keeps a stable `contentComponent` and swaps its `view` on update.
- Risks/study notes: portal content updates via `onbeforeupdate` mutation rather than remounting; `Object.assign(this.portalElement.style, attrs.style)` assumes `style` is object-like despite type also permitting string.

## `sources/perfetto/ui/src/widgets/radio_group.scss`
- Purpose: segmented-button radio-group styling with intent colors and disabled/fill-width variants.
- Key styling: inline-flex container with background tint; `.pf-radio-group__button.pf-active` gets card-like selected state; intent modifiers recolor active button.
- Integration: matches classes from `radio_group.ts`.
- Risks/study notes: disabled mode works by applying `pointer-events: none` to all descendants, which is simple but heavy-handed.

## `sources/perfetto/ui/src/widgets/radio_group.ts`
- Purpose: mutually exclusive button group supporting controlled and uncontrolled selection.
- Key symbols: `RadioGroupAttrs` (`initialValue`, `selectedValue`, `onValueChange`, `disabled`, `fillWidth`, `intent`); internal context `Provider`/`Consumer` shares selection state with `RadioGroup.Button`.
- Dependencies/integration: uses `createContext`, `classForIntent`, `classNames`, `Icon`; buttons render as `role="radio"` under `role="radiogroup"`.
- Risks/study notes: uncontrolled state is closure-local inside the component factory, so instance identity matters; keyboard handling supports Space/Enter activation but not arrow-key roving focus.

## `sources/perfetto/ui/src/widgets/resize_handle.scss`
- Purpose: minimal visual and hitbox styling for draggable resize dividers.
- Key styling/config: uses pseudo-elements to make a 1px visible line easier to grab; `--vertical` means horizontal bar for row-resize, `--horizontal` means vertical bar for col-resize.
- Integration: paired with `ResizeHandle` pointer logic and `SplitPanel`.
- Risks/study notes: hover affordance is entirely pseudo-element based; layout consumers must provide appropriate container sizing.

## `sources/perfetto/ui/src/widgets/resize_handle.ts`
- Purpose: reusable pointer-capture resize handle that reports deltas and absolute offsets.
- Key symbols: `ResizeHandleAttrs` supports `onResize`, `onResizeAbsolute`, start/end callbacks, and `direction`; internal state stores prior pointer coordinate and the handle element.
- Dependencies/integration: relies on pointer capture and `offsetParent` geometry; used by `SplitPanel`.
- Risks/study notes: `handleElement!` is assumed after `oncreate`; absolute positioning is relative to `offsetParent`, so parent CSS positioning is part of the contract; Mithril redraw is suppressed on pointermove for performance.

## `sources/perfetto/ui/src/widgets/section.scss`
- Purpose: simple bordered section/card styling.
- Key styling: `.pf-section` provides rounded border; nested `header` and `article` get basic padding and divider.
- Integration: class names line up with semantic `section/header/article` markup from `section.ts`.
- Risks/study notes: subtitle-specific styling class appears in TS but is not defined here.

## `sources/perfetto/ui/src/widgets/section.ts`
- Purpose: semantic content section with title and optional subtitle.
- Key symbols: `SectionAttrs` extends HTML attrs except native `title`, replacing it with required display `title` and optional `subtitle`.
- Dependencies/integration: straightforward Mithril wrapper over `section.pf-section`.
- Risks/study notes: string titles are wrapped in `h1`, so embedding many sections could create heading-level noise if consumers do not manage document semantics.

## `sources/perfetto/ui/src/widgets/select.scss`
- Purpose: themed wrapper styles for native `<select>`.
- Key styling: compact bordered control with min width, hover/focus border transitions, disabled opacity/pointer blocking.
- Integration: consumed by `select.ts`.
- Risks/study notes: deliberately opinionated `min-width: 80px`; keeps native select behavior rather than custom popup semantics.

## `sources/perfetto/ui/src/widgets/select.ts`
- Purpose: trivial Mithril wrapper for a styled native `<select>`.
- Key symbols: none beyond forwarding `HTMLInputAttrs`.
- Dependencies/integration: imports the SCSS and emits `select.pf-select`.
- Risks/study notes: behavior is entirely delegated to native select and supplied attrs/children.

## `sources/perfetto/ui/src/widgets/settings_shell.scss`
- Purpose: layout and presentation for a settings page shell plus individual settings cards.
- Key styling/config: sticky header with `--stuck` shadow, centered content width constraints, uppercase title; cards use CSS-grid and intent-colored left borders; focused cards animate highlight.
- Integration: tightly paired with `SettingsShell` and `SettingsCard`.
- Risks/study notes: sticky header depends on page/container scrolling behavior; focused-card highlight is transient CSS-only feedback.

## `sources/perfetto/ui/src/widgets/settings_shell.ts`
- Purpose: provides a scrollable settings page scaffold and a reusable settings-card component with linkability/focus behavior.
- Key symbols: `SettingsShellAttrs {title, stickyHeaderContent}`; `SettingsCardAttrs` adds `id`, `controls`, `focused`, `description`, `accent`, `linkHref`.
- Dependencies/integration: uses `IntersectionObserver` to toggle sticky-header shadow, `Card`, `Anchor`, `classForIntent`, `childrenValid`, `assertExists`.
- Risks/study notes: `SettingsCard` scrolls into view on focus transitions; `SettingsShell` assumes `.pf-settings-shell__title` and header exist for observer setup; link anchor is always rendered when `linkHref` is provided, hidden until hover by CSS.

## `sources/perfetto/ui/src/widgets/spinner.scss`
- Purpose: reusable CSS spinner animation.
- Key styling: `@keyframes pf-spinner-rotation`; border-top recolor creates the spinning arc; optional `.easing` changes timing function.
- Integration: consumed by `spinner.ts` and visually echoed in tree loading state.
- Risks/study notes: size is `1em`, so parent font size controls rendered spinner size.

## `sources/perfetto/ui/src/widgets/spinner.ts`
- Purpose: minimal spinner component.
- Key symbols: `SpinnerAttrs {easing?, className?}`.
- Dependencies/integration: only `classNames`; renders `.pf-spinner`.
- Risks/study notes: no aria attributes or label here, so accessibility responsibility stays with caller.

## `sources/perfetto/ui/src/widgets/split_panel.scss`
- Purpose: flexbox scaffold for two resizable panes and their resize handle.
- Key styling: root is positioned/overflow-hidden flex container; direction modifiers switch row vs column; child panels set `min-width/min-height: 0`.
- Integration: `position: relative` is explicitly needed because `ResizeHandle` computes offsets from `offsetParent`.
- Risks/study notes: sizing logic lives in TS; CSS mostly enables that logic.

## `sources/perfetto/ui/src/widgets/split_panel.ts`
- Purpose: two-pane splitter supporting horizontal/vertical layouts, controlled/uncontrolled sizing, percentage or pixel sizing, and first/second controlled panel modes.
- Key symbols: discriminated `SplitSize` (`{pixels}` or `{percent}`); `SplitPanelAttrs` exposes `direction`, `controlledPanel`, `initialSplit`, `split`, `minSize`, panel contents, `onResize`.
- Dependencies/integration: uses `ResizeHandle` and flexbox style calculations; internal uncontrolled state is stored in closure variables from factory construction.
- Risks/study notes: `onResizeAbsolute` calls `m.redraw()` during handle movement; `initialSplit` is only read once at factory creation; percentage and pixel semantics vary with `controlledPanel`, so parent code must interpret `onResize` consistently.

## `sources/perfetto/ui/src/widgets/sql_ref.ts`
- Purpose: renders a table-row reference with popup actions for copying the row ID or a SQL query.
- Key symbols: `SqlRefAttrs {table, id?, idColumnName?, additionalMenuItems?}`.
- Dependencies/integration: builds on `Anchor`, `PopupMenu`, `MenuItem`, `copyToClipboard`, and semantic `Icons`.
- Risks/study notes: SQL text is interpolated directly for clipboard convenience, not escaped; when `id` is absent, popup features disappear and plain `table[Unknown]` text is shown.

## `sources/perfetto/ui/src/widgets/stack.scss`
- Purpose: generic stack layout primitives for vertical/horizontal flex layouts and fixed/auto children.
- Key styling: `.pf-stack` supports orientation, spacing modifiers, wrap, inline, fill-height; `.pf-stack-auto` grows/shrinks, `.pf-stack-fixed` does not.
- Integration: used by chip rows and other widget layouts.
- Risks/study notes: `fill-height` forces `overflow-y: hidden`, which may clip children if callers expect scrolling.

## `sources/perfetto/ui/src/widgets/stack.ts`
- Purpose: simple flex stack abstraction with helper child containers.
- Key symbols: `StackAttrs` (`orientation`, `fillHeight`, `spacing`, `wrap`, `inline`); `StackAuto`; `StackFixed`.
- Dependencies/integration: uses shared spacing helpers from `common`.
- Risks/study notes: styling semantics are intentionally thin; `StackAuto` and `StackFixed` rely on parent `.pf-stack` flex context to behave meaningfully.

## `sources/perfetto/ui/src/widgets/switch.ts`
- Purpose: convenience alias for rendering a `Checkbox` in `'switch'` variant.
- Key symbols: none beyond forwarded `CheckboxAttrs`.
- Dependencies/integration: depends entirely on `Checkbox` implementation/styling elsewhere.
- Risks/study notes: no extra behavior; any switch-specific accessibility or styling lives in `Checkbox`.

## `sources/perfetto/ui/src/widgets/tab_strip.scss`
- Purpose: legacy/deprecated tab-strip styling.
- Key styling: horizontal tab row with simple active underline and optional left/right icon spacing.
- Integration: used by deprecated `TabStrip`.
- Risks/study notes: much lighter feature set than newer `tabs.scss`; file header year is 2026 while TS deprecates the component in favor of `Tabs`.

## `sources/perfetto/ui/src/widgets/tab_strip.ts`
- Purpose: deprecated simple controlled tab-strip component.
- Key symbols: `TabOption` and `TabStripAttrs`; `onTabChange` is mandatory and active tab is fully controlled via `currentTabKey`.
- Dependencies/integration: only depends on `Icon`; inline helper renders either string icons or arbitrary children.
- Risks/study notes: no content rendering, close buttons, menus, rename, or reorder support; kept for compatibility while callers migrate to `Tabs`.

## `sources/perfetto/ui/src/widgets/tabs.scss`
- Purpose: modern tab system styling with active tabs, hover menu buttons, rename input, drag/drop markers, and right-side toolbar support.
- Key styling: root is full-height column; active tab overlaps bottom border; wrapper modifiers indicate drag source and drop-before/after positions.
- Integration: matches stateful behaviors in `tabs.ts`.
- Risks/study notes: drag indicators are box-shadow based; `display: contents` on wrappers is used for drag/drop class plumbing and may have browser/accessibility caveats.

## `sources/perfetto/ui/src/widgets/tabs.ts`
- Purpose: full-featured tabs widget with controlled/uncontrolled active state, close buttons, hover menus, inline rename, drag-reorder, new-tab affordance, and right-side content.
- Key symbols: `TabsTab` bundles handle and content; `TabsAttrs` includes callbacks for change/close/rename/reorder/new-tab; `TabHandle` encapsulates per-tab interaction wiring.
- Dependencies/integration: uses `Button`, `PopupMenu`, `PopupPosition`, `Icon`, `Icons`, `Gate`, `isEmptyVnodes`, `maybeUndefined`, `classNames`; content rendering keeps all tab bodies mounted through `Gate`.
- Risks/study notes: uncontrolled active state is updated on pointerdown, not click; rename only works when `title` is a string; drag/drop reorder computes insertion by `beforeKey`, so parent must re-materialize tab order correctly; middle-click close is wired through `onauxclick`.

## `sources/perfetto/ui/src/widgets/tag_input.scss`
- Purpose: text-input-like container for inline chips plus editable tag entry.
- Key styling: flex-wrap chip row with optional left icon, themed hover/focus borders, and gap/padding aligned with text input styling.
- Integration: class names pair with `tag_input.ts`.
- Risks/study notes: input grows to fill remaining space; border transition variables depend on shared theme tokens.

## `sources/perfetto/ui/src/widgets/tag_input.ts`
- Purpose: chip/tag editor where tags are rendered inline before a text input, supporting optional controlled text state.
- Key symbols: `TagInputAttrs` exposes `tags`, `onTagAdd`, `onTagRemove`, optional `value`/`onChange`, `leftIcon`, and `renderTag`.
- Dependencies/integration: uses `findRef` to focus inner input when container is clicked, `Chip`, `Stack`, and `Icon`; default tag renderer double-clicks to reinsert a tag into the input when `onChange` exists.
- Risks/study notes: Enter adds raw `el.value` without trimming before callback even though emptiness check uses `trim()`; uncontrolled mode clears DOM value directly; backspace deletes last tag only when input is empty.

## `sources/perfetto/ui/src/widgets/text_input.scss`
- Purpose: themed text-input wrapper with optional left icon.
- Key styling: inline-flex wrapper, focused/disabled border states via `:has()`, flexible inner input with native styles removed.
- Integration: class contract used by `text_input.ts`.
- Risks/study notes: relies on CSS `:has()`, which is modern-browser dependent; disabled appearance is attached to child input presence.

## `sources/perfetto/ui/src/widgets/text_input.ts`
- Purpose: styled input component that can expose high-level string callbacks in addition to raw DOM events.
- Key symbols: `TextInputAttrs` extends HTML input attrs with `autofocus`, `leftIcon`, `onInput(value)`, `onChange(value)`.
- Dependencies/integration: wraps native `<input>` plus `Icon`; composes caller-provided raw `oninput`/`onchange` with string callbacks.
- Risks/study notes: `onChange` maps to native `change`, so it fires on blur/commit semantics rather than every keystroke; autofocus manually queries nested input in `oncreate`.

## `sources/perfetto/ui/src/widgets/text_paragraph.scss`
- Purpose: whitespace-preserving paragraph styling.
- Key styling: `white-space: pre-wrap`, modest vertical padding, and word breaking.
- Integration: supports `TextParagraph`.
- Risks/study notes: designed for plain text rather than rich markup.

## `sources/perfetto/ui/src/widgets/text_paragraph.ts`
- Purpose: render plain text paragraphs with optional whitespace compression, plus a simple multi-paragraph wrapper.
- Key symbols: `TextParagraphAttrs {text, compressSpace?}`; `MultiParagraphTextAttrs {className?}`.
- Dependencies/integration: only uses `classNames`.
- Risks/study notes: default `compressSpace=true` aggressively collapses repeated whitespace via regex before rendering; despite importing `classNames`, `TextParagraph` itself does not use it.

## `sources/perfetto/ui/src/widgets/tooltip.scss`
- Purpose: portal and cursor-tooltip styling for tooltip overlays.
- Key styling: `.pf-tooltip-portal` has higher `z-index` than popup portal; `.pf-cursor-tooltip` defines a small non-interactive floating style.
- Integration: `tooltip.ts` actually reuses `.pf-popup` styles for anchored tooltips; `.pf-cursor-tooltip` appears reserved for other tooltip patterns.
- Risks/study notes: coexistence of popup-based and cursor-tooltip classes suggests multiple tooltip styles in the broader codebase.

## `sources/perfetto/ui/src/widgets/tooltip.ts`
- Purpose: hover-driven anchored tooltip built on `Portal` and Popper.
- Key symbols: `TooltipAttrs` mirrors popup positioning/offset/fit-content options but omits popup-group and controlled-open complexity.
- Dependencies/integration: uses Popper, `Portal`, `PopupPosition`, DOM helpers, and `ExtendedModifiers`; reuses `.pf-popup` and `.pf-popup-arrow` structure/styling.
- Risks/study notes: trigger `onmouseenter`/`onmouseleave` are overwritten, not composed; mounting-container logic appears to have a likely typo/comment mismatch (`closestModal` queries `.pf-overlay-container` instead of a modal class).

## `sources/perfetto/ui/src/widgets/track_shell.scss`
- Purpose: presentation layer for Perfetto track headers/shells, sticky summary behavior, buttons, subtitle placement, drag/drop indicators, and error-state canvas.
- Key styling/config: CSS variables `--height`, `--depth`, `--sticky-top` control layout and sticky stacking; summary/expanded states recolor the shell; buttons/subtitles/chips/title popup zones are grid-positioned.
- Integration: coupled to `track_shell.ts` DOM structure and drag class names.
- Risks/study notes: sticky stacking relies on depth-derived z-index math; error canvas uses striped background mixins; lite mode hides title text by making it transparent rather than removing it.

## `sources/perfetto/ui/src/widgets/track_shell.ts`
- Purpose: UI shell for track rows, handling collapse/expand, sticky summary layout, content-mouse interactions, drag-reorder affordances, and crash reporting popup.
- Key symbols: `TrackShellAttrs` includes title/subtitle, collapse state, height, chips/buttons, error, summary/lite/highlight/reorderable modes, pointer callbacks, and tree-move callbacks.
- Dependencies/integration: uses geometry helpers (`currentTargetOffset`, `Bounds2D`, `Vector2D`, `clamp`), Mithril utilities, `Button`/`ButtonBar`, `Chip`, `Popup`, `Stack`, semantic `Icons`; `renderCrashButton()` opens a popup whose action rethrows the stored error.
- Important implementation: shell click toggles collapse and may request instant scroll-into-view on update; content click suppresses propagation after drag-selection heuristics or if `onTrackContentClick` returns true; drag/drop zones differ for summary tracks (thirds) vs regular tracks (halves).
- Risks/study notes: selection-detection threshold is heuristic (`manhattanDistance > 1`); crash-report button literally throws `error`, so callers must rely on global error capture; `getTargetContainerSize()` uses `event.target`, not `currentTarget`, which may vary if nested content exists.

## `sources/perfetto/ui/src/widgets/tree.scss`
- Purpose: CSS-only tree/table presentation with expandable rows, loading indicator, nested child grids, and an alternate bordered table variant.
- Key styling/config: `.pf-tree` is a two-column CSS grid; node state classes `pf-collapsed`, `pf-expanded`, `pf-loading` drive gutter caret/spinner; `.pf-tree-children` uses `subgrid` and left rule/indent; `.pf-tree--bordered` converts the tree into card/table styling.
- Integration: expects DOM to emit `pf-tree-node`, `pf-tree-left`, `pf-tree-right`, `pf-tree-gutter`, and child containers with sibling ordering such that `pf-collapsed + .pf-tree-children` can hide descendants.
- Risks/study notes: bordered variant hardcodes deeper nested left padding for only a few levels; `subgrid` support is browser-dependent; embedded spinner references `pf-spinner-rotation` by name, coupling this stylesheet to spinner keyframes defined elsewhere.
