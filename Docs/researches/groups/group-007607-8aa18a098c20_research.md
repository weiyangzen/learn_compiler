## `sources/perfetto/ui/src/widgets/accordion.ts`
- Purpose: Mithril accordion primitives built on native `<details>/<summary>`, with optional single-open grouping.
- Key symbols: `Accordion` creates a shared `name` via `shortUuid()` when `multi` is false and passes it through `createContext`; `AccordionSection` owns `isOpen`, updates it from `ontoggle`, and gates hidden body content with `Gate` to avoid rendering closed sections.
- Dependencies/integration: imports `Icon`, `Gate`, and Mithril context helpers; styles are provided by `accordion.scss`.
- Risks/study: `defaultOpen` is only read in the constructor, so later attr changes do not resync state; `onupdate` explicitly strips `name="null"` because Mithril clears attributes via property assignment.

## `sources/perfetto/ui/src/widgets/action_button_helper.ts`
- Purpose: tiny state machine for async action buttons with delayed loading state and temporary success state.
- Key symbols: `ActionState`, private `_state`, `execute(action)`; timers defer transition to `'working'` and reset `'done'` back to `'idle'`, with explicit `m.redraw()` calls.
- Dependencies/integration: only depends on Mithril redraw; reused by copy/download button widgets.
- Risks/study: no `try/finally` or error handling, so rejected actions can leave state/timers inconsistent and never reach `'done'`/`'idle'`.

## `sources/perfetto/ui/src/widgets/anchor.scss`
- Purpose: theme styling for `.pf-anchor` links and optional start/end icons.
- Key symbols/config: imports `../assets/theme`; uses `$border-radius`, `color_hover(transparent)`, and `focus` mixin; hover thickens underline and adds background.
- Dependencies/integration: class names must match `Anchor`/`linkify` output in `anchor.ts`.
- Risks/study: visual affordances depend on theme CSS variables like `--pf-color-primary`; icon spacing is only 1px, so alignment is tightly coupled to icon font metrics.

## `sources/perfetto/ui/src/widgets/anchor.ts`
- Purpose: anchor wrapper with optional icons plus `linkify()` utility for turning URLs in plain text into clickable Mithril nodes.
- Key symbols: `Anchor` forwards most HTML anchor attrs and wraps children with `Icon` nodes; `linkify(text)` splits by regex `/(https?:\/\/[^\s]+)|(go\/[^\s]+)/g` and emits `Anchor` instances.
- Dependencies/integration: imports `HTMLAnchorAttrs` and `Icon`; styling comes from `anchor.scss`.
- Risks/study: `linkify` uses simple regex-based parsing, so trailing punctuation and complex URL edge cases are not handled; `go/...` links are forced to `http://`, not `https://`.

## `sources/perfetto/ui/src/widgets/box.scss`
- Purpose: spacing/fill-height CSS for a generic box container.
- Key symbols/config: base `.pf-box` padding is `4px`; modifier classes `pf-box--fill-height` and `pf-spacing-{none,small,medium,large}` adjust height/overflow or padding.
- Dependencies/integration: intended for `Box` in `box.ts` and `classForSpacing()` values from `common.ts`.
- Risks/study: spacing is hardcoded in pixels, so token changes require editing both SCSS and TS spacing mapping.

## `sources/perfetto/ui/src/widgets/box.ts`
- Purpose: generic padded container component with standardized spacing classes.
- Key symbols: `BoxAttrs` extends `HTMLAttrs` with `fillHeight` and `spacing`; `Box.view()` combines caller classes with `pf-box--fill-height` and `classForSpacing(spacing)`.
- Dependencies/integration: depends on `classNames`, `classForSpacing`, and `box.scss`.
- Risks/study: defaults to `spacing='medium'`; component is purely presentational and forwards arbitrary attrs to the root.

## `sources/perfetto/ui/src/widgets/button.scss`
- Purpose: core button styling for variants, intents, compact/icon-only modes, loading spinner, button bars, and grouped buttons.
- Key symbols/config: `filled-color-scheme` mixin, `pf-spinner-rotation` keyframes, variant classes `pf-button--filled|outlined|minimal`, state classes like `pf-button--loading`, `pf-active`, `pf-compact`, `pf-icon-only`.
- Dependencies/integration: consumes theme mixins/functions and CSS vars; class contracts match `Button`, `ButtonBar`, and `ButtonGroup`.
- Risks/study: loading state hides label/icons via `visibility: hidden`; button-group border merging assumes adjacent `.pf-button` siblings and 1px outlined borders.

## `sources/perfetto/ui/src/widgets/button.ts`
- Purpose: flexible Mithril button abstraction supporting icon-only or labeled buttons, intents/variants, tooltips, popup-dismiss semantics, and loading visuals.
- Key symbols: `ButtonVariant`, `ButtonAttrs` union (`LabelButtonAttrs | IconButtonAttrs`), `Button.view()`, `renderIcon()`, `classForVariant()`, plus `ButtonBar` and `ButtonGroup`.
- Dependencies/integration: imports `Icon`, `Tooltip`, `Popup.DISMISS_POPUP_GROUP_CLASS`, `classForIntent`, `isEmptyVnodes`, and `assertUnreachable`; styling comes from `button.scss`.
- Risks/study: tooltip wrapping changes DOM shape around the button; `type` defaults to `'button'` to avoid form submission, and the comment contains a typo (`'buton'`) but code is correct.

## `sources/perfetto/ui/src/widgets/callout.scss`
- Purpose: callout/banner styling with intent-based tinting and optional icon slot.
- Key symbols/config: nested `color-theme` mixin, `.pf-callout__content`, intent classes using `classForIntent` outputs, and border/background derived from `currentColor`.
- Dependencies/integration: imported by `Callout`; depends on theme variables and border radius.
- Risks/study: using `currentColor` for border tint means text/icon color choice directly affects border contrast.

## `sources/perfetto/ui/src/widgets/callout.ts`
- Purpose: callout component for inline notices, optionally dismissible.
- Key symbols: `CalloutAttrs` adds `icon`, `intent`, `dismissible`, `onDismiss`; `Callout.view()` renders optional `Icon`, content span, and compact `Button` with `close` icon.
- Dependencies/integration: uses `classForIntent`, `classNames`, `Button`, `Icon`, and `callout.scss`.
- Risks/study: `dismissible` only renders the button; actual visibility/removal is external via `onDismiss`.

## `sources/perfetto/ui/src/widgets/card.scss`
- Purpose: card and stacked-card styling with optional interactive hover behavior.
- Key symbols/config: `@layer pf-widgets`, `.pf-card`, `.pf-card-stack`, and horizontal modifier `.pf-card-stack--horizontal`; stack removes inner card borders/shadows and adds shared container border/shadow.
- Dependencies/integration: expects `pf-interactive` class from `card.ts`; theme tokens provide shadow/radius.
- Risks/study: card stack hover behavior is different from standalone interactive cards, replacing shadow emphasis with background change.

## `sources/perfetto/ui/src/widgets/card.ts`
- Purpose: simple card container and card stack layout components.
- Key symbols: `CardAttrs.interactive`, `Card.view()` applying `pf-interactive`, `CardStackAttrs.direction`, and `CardStack.view()` using `.pf-card-stack--horizontal` when needed.
- Dependencies/integration: imports `classNames`, `HTMLAttrs`, and `card.scss`.
- Risks/study: `Card` uses `class` rather than `className` on the vnode attrs, which Mithril accepts but differs from most sibling components.

## `sources/perfetto/ui/src/widgets/checkbox.scss`
- Purpose: custom styling for hidden-native checkbox and switch variants.
- Key symbols/config: `.pf-checkbox`, `.pf-checkbox__box--check`, `.pf-checkbox__box--switch`, SVG tick handling, and switch-thumb animation based on `$switch-slide-distance`.
- Dependencies/integration: class names match `Checkbox` markup in `checkbox.ts`; theme mixins provide focus and animation timing.
- Risks/study: native input is visually hidden but still the real control, so label/input DOM structure must stay intact for accessibility and state sync.

## `sources/perfetto/ui/src/widgets/checkbox.ts`
- Purpose: checkbox/switch wrapper with optional left/right labels.
- Key symbols: `CheckboxAttrs` adds `label`, `labelLeft`, `variant`; `Checkbox.view()` renders a `<label>` root, hidden `<input type=checkbox>`, then either switch span or SVG tick box.
- Dependencies/integration: imports `classNames`, `HTMLCheckboxAttrs`, and `checkbox.scss`.
- Risks/study: most forwarded `HTMLCheckboxAttrs` are spread onto the outer `<label>`, while the real `<input>` only gets `disabled` and `checked`; handlers/`name`/`value` attrs therefore do not reach the input unless added elsewhere.

## `sources/perfetto/ui/src/widgets/chip.scss`
- Purpose: chip/tag styling with intent tinting, optional icon, compact mode, and embedded remove button spacing.
- Key symbols/config: `color-theme` mixin, `.pf-chip__label`, `.pf-chip__icon`, `.pf-chip--rounded`, and compact adjustments.
- Dependencies/integration: matches `Chip` markup; reuses button styles for embedded remove action.
- Risks/study: chip width handling relies on text overflow in `.pf-chip__label`; embedded `.pf-button` spacing assumes the remove control uses that class directly.

## `sources/perfetto/ui/src/widgets/chip.ts`
- Purpose: presentational chip/tag component with optional icon and remove affordance.
- Key symbols: `ChipAttrs`, `Chip.view()`, optional `Icon`, and removable close `Button` that calls `onRemove`.
- Dependencies/integration: uses `classForIntent`, `classNames`, `Icon`, `Button`, and `chip.scss`.
- Risks/study: `loading` is declared in `ChipAttrs` but never used; removal behavior is fully caller-controlled.

## `sources/perfetto/ui/src/widgets/code_snippet.scss`
- Purpose: styling for framed code snippets with header/action bar.
- Key symbols/config: `.pf-code-snippet`, `.pf-code-snippet-header`, `.pf-code-snippet-language`, and `pre` overflow/font sizing.
- Dependencies/integration: consumed by `CodeSnippet`; depends on theme border/radius vars.
- Risks/study: no syntax-highlighting classes are defined here; this is purely structural presentation.

## `sources/perfetto/ui/src/widgets/code_snippet.ts`
- Purpose: read-only code display with copy and optional download actions.
- Key symbols: `CodeSnippetAttrs` (`text`, `language`, `downloadFileName`), `CodeSnippet.view()`, `ButtonBar`, `CopyToClipboardButton`, and `DownloadToFileButton`.
- Dependencies/integration: uses `classNames` and minimal button variants; styling from `code_snippet.scss`.
- Risks/study: code is rendered as plain text inside `<pre><code>` with no highlighting; attr name `class` is normalized into `className`.

## `sources/perfetto/ui/src/widgets/combobox.scss`
- Purpose: popup/menu styling for the combobox suggestion list and keyboard-help footer.
- Key symbols/config: `.pf-combobox__popup`, `.pf-combobox__menu`, `.pf-combobox__item.pf-highlight`, and `.pf-combobox__footer` with `<kbd>` styling.
- Dependencies/integration: class names align with `Combobox` and `SuggestionItem`.
- Risks/study: highlighted row uses `--pf-on-color-primary`, which must exist in theme scope; popup content padding is explicitly stripped.

## `sources/perfetto/ui/src/widgets/combobox.ts`
- Purpose: text input with filterable popup suggestions, keyboard navigation, and free-form fallback item.
- Key symbols: `ComboboxSuggestion`, `Combobox`, internal `isOpen`/`highlightIdx`, `SuggestionItem`, `buildOptionsList()`, fuzzy matching via `FuzzyFinder`, and exact-match fallback `"Use 'value'"`.
- Dependencies/integration: uses `Popup`, `TextInput`, `Menu/MenuItem/MenuDivider`, `HotkeyGlyphs/Keycap`, `classNames`, and `combobox.scss`.
- Risks/study: blur closes the popup immediately, so click/focus timing with popup items is important; fuzzy filtering is skipped while closed for performance; filtered and full lists intentionally duplicate matching items per the documented spec.

## `sources/perfetto/ui/src/widgets/common.ts`
- Purpose: shared widget typing and enum helpers for forwarded HTML attrs, intents, and spacing classes.
- Key symbols: `HTMLAttrs` and related interfaces, `Intent`, `classForIntent()`, `Spacing`, and `classForSpacing()`.
- Dependencies/integration: imported across most widget components; `assertUnreachable` enforces exhaustive enum/string handling.
- Risks/study: `HTMLAttrs` includes an arbitrary key/value escape hatch, which improves flexibility but weakens static guarantees around attr placement.

## `sources/perfetto/ui/src/widgets/copy_to_clipboard_button.ts`
- Purpose: copy action button with loading/success state and optional label/tooltip.
- Key symbols: `CopyToClipboardButtonAttrs`, closure-scoped `ActionButtonHelper`, icon swap between `Icons.Copy` and `Icons.Check`, and async `onclick` that resolves `textToCopy`.
- Dependencies/integration: depends on `copyToClipboard`, `Button`, `isEmptyVnodes`, and semantic icon constants.
- Risks/study: inherits `ActionButtonHelper`’s exception-path weakness; as a factory function component, helper state is tied to the component instance returned by `CopyToClipboardButton()`.

## `sources/perfetto/ui/src/widgets/copyable_link.ts`
- Purpose: link-like control that copies a URL instead of navigating.
- Key symbols: `CopyableLinkAttrs`, `CopyableLink.view()`, and `Anchor` with `onclick` that `preventDefault()`s and calls `copyToClipboard(url)`.
- Dependencies/integration: built from `Anchor` and clipboard helper; optional `content_copy` icon.
- Risks/study: `target="_blank"` is set even though normal navigation is suppressed; copying is fire-and-forget with no completion/error feedback.

## `sources/perfetto/ui/src/widgets/cursor_tooltip.ts`
- Purpose: tooltip permanently attached to cursor position using Popper virtual elements and portal mounting.
- Key symbols: `CursorTooltip`, private `VElement` implementing `VirtualElement`, module-level `globalMousePos`, `createPopper`, and document `mousemove` binding managed by `DisposableStack`.
- Dependencies/integration: uses `Portal`, `bindEventListener`, Popper, geometry helpers, `PopupPosition`, and `classNames`.
- Risks/study: `onContentMount` sets the virtual element from `globalMousePos`; behavior before the first mousemove depends on how `Vector2D` handles undefined input, despite `VElement` defaulting to `(0,0)`.

## `sources/perfetto/ui/src/widgets/details_shell.scss`
- Purpose: structural styling for details panels with sticky-ish header bar and scrollable content area.
- Key symbols/config: `.pf-details-shell`, `.pf-header-bar`, `.pf-header-title`, `.pf-header-description`, `.pf-header-buttons`, and `.pf-fill-height`.
- Dependencies/integration: used by `DetailsShell` in `details_shell.ts`.
- Risks/study: header/content sizing assumes a column flex container; overflow behavior changes when `pf-fill-height` is present.

## `sources/perfetto/ui/src/widgets/details_shell.ts`
- Purpose: consistent wrapper for detail panels with title, description, action slot, and content region.
- Key symbols: `DetailsShellAttrs`, `DetailsShell.view()`, and conditional `pf-fill-height` via `classNames`.
- Dependencies/integration: only depends on Mithril and `details_shell.scss`.
- Risks/study: `fillHeight` defaults to `true`, so consumers opt out rather than opt in.

## `sources/perfetto/ui/src/widgets/download_to_file_button.ts`
- Purpose: button for downloading dynamic/static text content to a file with transient success state.
- Key symbols: `DownloadToFileButtonAttrs`, per-instance `ActionButtonHelper`, `download()` call with optional `filePicker`, and icon swap `Icons.Download`/`Icons.Check`.
- Dependencies/integration: uses `Button`, semantic icons, and `download_utils`.
- Risks/study: same exception-state caveat as `ActionButtonHelper`; content supplier is resolved lazily on click.

## `sources/perfetto/ui/src/widgets/drawer_panel.scss`
- Purpose: layout/styling for a bottom drawer panel with draggable handle, tab strip, and active-tab visuals.
- Key symbols/config: `.pf-drawer-panel__main|__handle|__tabs|__tab|__drawer`, active class `pf-drawer-panel__tab--active`, and row-resize cursor/touch-action settings.
- Dependencies/integration: class names map directly to `DrawerPanel`/`Tab` output.
- Risks/study: handle/tab hit areas are intertwined; styles assume tabs are rendered inside the handle and overlap drawer borders.

## `sources/perfetto/ui/src/widgets/drawer_panel.ts`
- Purpose: composite panel with main content above a resizable/collapsible bottom drawer, supporting simple content mode or tabbed mode.
- Key symbols: `Tab`, `DrawerTab`, `DrawerPanelVisibility`, `DrawerPanel`, drag state (`dragStartY`, `heightWhenDragStarted`), `renderTabs()`, `renderTabContent()` with `Gate`, and `toggleVisibility()`.
- Dependencies/integration: uses `Button`, `ButtonBar`, `Icons`, `classNames`, `ResizeObserver`, and `MithrilEvent`.
- Risks/study: uncontrolled `internalActiveTab` is only updated on click and may go stale if `tabs` changes; height/visibility are partly controlled and partly internal, so consumers need to choose a consistent mode.

## `sources/perfetto/ui/src/widgets/editor.scss`
- Purpose: minimal wrapper styling for embedded CodeMirror editor instances.
- Key symbols/config: `.pf-editor`, `.cm-editor`, `.cm-scroller`, and `pf-editor--fill-height`.
- Dependencies/integration: expects CodeMirror DOM structure from `editor.ts`.
- Risks/study: font and height styling are intentionally shallow; deeper CodeMirror theming comes from runtime extensions, not SCSS here.

## `sources/perfetto/ui/src/widgets/editor.ts`
- Purpose: Mithril wrapper around CodeMirror with optional controlled text, language modes, readonly mode, and custom keybindings.
- Key symbols: `EditorAttrs`, `Editor.oncreate()` building `EditorView`, `dispatch(tr, view)` for change propagation, language switch (`perfetto-sql`/`javascript`), and callbacks `onExecute`/`onSave`/`onFormat`/`onUpdate`.
- Dependencies/integration: imports CodeMirror packages, Perfetto SQL language, `removeFalsyValues`, `classNames`, and `editor.scss`.
- Risks/study: controlled mode only syncs when `attrs.text !== latestText`; the wrapper redraws Mithril on command callbacks and text changes, which keeps host UI in sync but can amplify expensive parent redraws.

## `sources/perfetto/ui/src/widgets/empty_state.scss`
- Purpose: centered “nothing to show” presentation with large icon, title, and content slot.
- Key symbols/config: `.pf-empty-state`, `__main-icon`, `__title`, `__content`, and `--fill-height`.
- Dependencies/integration: used by `EmptyState`; theme variables drive muted coloring.
- Risks/study: root enforces single-line overflow behavior (`white-space: nowrap`), so long child content may be clipped unless it overrides that styling.

## `sources/perfetto/ui/src/widgets/empty_state.ts`
- Purpose: reusable empty/loading/placeholder widget.
- Key symbols: `EmptyStateAttrs`, default `icon = Icons.NoData`, optional `title`, and `fillHeight` class handling via `classNames`.
- Dependencies/integration: imports `Icon`, semantic icon constants, `HTMLAttrs`, and `empty_state.scss`.
- Risks/study: children are always wrapped in `.pf-empty-state__content`; callers needing multiline content may need custom CSS to override the SCSS defaults.

## `sources/perfetto/ui/src/widgets/error.scss`
- Purpose: minimal styling for error text blocks.
- Key symbols/config: `.pf-error` sets padding, danger color, and light font weight.
- Dependencies/integration: used only by `renderError()` in `error.ts`.
- Risks/study: presentation is intentionally sparse; no iconography or layout affordances are included.

## `sources/perfetto/ui/src/widgets/error.ts`
- Purpose: tiny helper for rendering error content.
- Key symbols: `renderError(children)` returning `m('.pf-error', children)`.
- Dependencies/integration: depends only on Mithril and `error.scss`.
- Risks/study: function form avoids component state/lifecycle entirely; callers supply all semantics/content.

## `sources/perfetto/ui/src/widgets/flamegraph.scss`
- Purpose: extensive layout/styling for the flamegraph widget, its filter bar, tooltip popup, and filter-builder popup.
- Key symbols/config: `.pf-flamegraph`, `.filter-bar`, `.pf-tag-input` overrides, `.pf-flamegraph-tooltip-popup`, and `.pf-filter-builder` sub-elements.
- Dependencies/integration: tightly coupled to many classes emitted by `flamegraph.ts`, plus shared widget classes like `.pf-chip`, `.pf-button-bar`, `.pf-select`.
- Risks/study: several selectors reach into child widget internals (`.pf-tag-input .pf-stack`, `.pf-chip`, `.pf-select`), so refactors in those widgets can break flamegraph layout.

## `sources/perfetto/ui/src/widgets/flamegraph.ts`
- Purpose: large interactive flamegraph viewer with filtering, pivoting, zoom, canvas rendering, tooltip actions, and copy/export helpers.
- Key symbols: schema/state types (`FLAMEGRAPH_FILTER_SCHEMA`, `FLAMEGRAPH_VIEW_SCHEMA`, `FLAMEGRAPH_STATE_SCHEMA`), core data types (`FlamegraphNode`, `FlamegraphQueryData`), `Flamegraph` component state, `computeRenderNodes()`, filter parsing (`splitFilters`, `parseFilter`), display helpers, and cached color generation.
- Dependencies/integration: pulls in many sibling widgets (`Button`, `Chip`, `Popup`, `Select`, `TagInput`, `RadioGroup`, `VirtualOverlayCanvas`, `PopupMenu`, etc.), `zod` for serializable state shape, and multiple base helpers (`Monitor`, `hash`, geometry/color/assert utilities).
- Risks/study: this file mixes state management, UI composition, and canvas rendering in one unit; copy-stack helpers walk `nodes` by repeated `find()`, tooltip/canvas hover state is manually synchronized, and filters/pivot state have many special cases worth tracing before modification.

## `sources/perfetto/ui/src/widgets/form.scss`
- Purpose: styling for forms, labels, sections, grids/rows, and common embedded inputs.
- Key symbols/config: `.pf-form__button-bar|__label|__row|__grid|__section`, invalid styling for `.pf-select` and `.pf-text-input`, and popup-menu spacing override.
- Dependencies/integration: class names are produced by `Form`, `FormLabel`, `FormRow`, `FormGrid`, `FormSection`.
- Risks/study: validation styles assume specific child widget class structures, notably `.pf-text-input:has(input:invalid)`.

## `sources/perfetto/ui/src/widgets/form.ts`
- Purpose: opinionated form wrapper with standard buttons plus helper layout/label components.
- Key symbols: `FormAttrs`, `Form.view()`, `maybeDisableSubmitButton()`, and companion components `FormLabel`, `FormRow`, `FormGrid`, `FormSection`.
- Dependencies/integration: uses `Button`, `Popup.DISMISS_POPUP_GROUP_CLASS`, `Intent`, and `ButtonVariant`.
- Risks/study: `onCancel` exists in attrs/comments but is never wired to the cancel button; submit handling is button-click based rather than a dedicated form `onsubmit`, so Enter-key/native submission paths deserve verification.

## `sources/perfetto/ui/src/widgets/grid.scss`
- Purpose: full styling system for grid/table presentation, header cells, body cells, virtualization puck, resize handles, and drag-reorder indicators.
- Key symbols/config: `.pf-grid`, `.pf-grid-header-cell`, `.pf-grid-cell`, `.pf-grid__cell-container`, resize handle and drag-over pseudo-elements, plus alignment/wrap/nullish/hint modifiers.
- Dependencies/integration: matches markup from `Grid`, `GridHeaderCell`, and `GridCell`; uses CSS custom props for column widths and padding.
- Risks/study: many hover-only controls are hidden/shown through class conventions (`pf-visible-on-hover`, `pf-visible-on-row-hover`), so DOM/class consistency is critical.

## `sources/perfetto/ui/src/widgets/grid.ts`
- Purpose: low-level tabular layout component with optional virtualization, autosizing, manual resizing, copy-as-TSV, and column drag-reordering.
- Key symbols: `GridHeaderCell`, `GridCell`, `GridColumn`, `PartialRowData`, `GridAttrs`, `Grid`, `measureColumns()`, `maybeAutosizeColumns()`, `renderVirtualizedGridBody()`, and grid-level drag state.
- Dependencies/integration: uses `VirtualScrollHelper`, `PopupMenu/MenuItem`, `Button`, `PopupPosition`, `classNames`, and several utilities; companion SCSS defines most behavior.
- Risks/study: grid is intentionally presentation-only, so callers must supply `GridHeaderCell`/`GridCell` markup themselves; autosizing clones the whole grid DOM for measurement, which is convenient but potentially expensive on large/complex grids.

## `sources/perfetto/ui/src/widgets/grid_layout.scss`
- Purpose: responsive CSS grid that auto-fits columns with a minimum width and shared gutter.
- Key symbols/config: `.pf-grid-layout`, `.pf-grid-layout-column`, `grid-template-columns: repeat(auto-fit, minmax(350px, 1fr))`, and word-break rules.
- Dependencies/integration: paired with `GridLayout` and `GridLayoutColumn`.
- Risks/study: minimum 350px columns can force single-column layouts earlier than expected on narrow containers.

## `sources/perfetto/ui/src/widgets/grid_layout.ts`
- Purpose: simple responsive layout helpers for arranging arbitrary widgets into columns.
- Key symbols: `GridLayout` and `GridLayoutColumn`, both thin wrappers that just emit the expected CSS classes.
- Dependencies/integration: relies entirely on `grid_layout.scss`.
- Risks/study: logic is entirely in CSS; component comments document intended usage patterns more than runtime behavior.

## `sources/perfetto/ui/src/widgets/hotkey.scss`
- Purpose: visual styling for rendered hotkey glyphs and keycaps.
- Key symbols/config: `kbd.pf-keycap`, spacing modifier `pf-spacing-large`, and `.pf-hotkey` inline-flex layout.
- Dependencies/integration: used by `HotkeyGlyphs`, `KeycapGlyph`, and `Keycap`.
- Risks/study: inherits surrounding font by design, except icons rendered inside keycaps come from the icon widget.

## `sources/perfetto/ui/src/widgets/hotkey_context.scss`
- Purpose: focus-ring and sizing styles for keyboard-hotkey capture contexts.
- Key symbols/config: `.pf-hotkey-context`, `--show-focus-ring` modifier using `:focus-within::after`, and `--fill-height`.
- Dependencies/integration: emitted by `HotkeyContext`.
- Risks/study: focus ring uses an overlay pseudo-element with `z-index: 10`; comments acknowledge broader z-index coupling.

## `sources/perfetto/ui/src/widgets/hotkey_context.ts`
- Purpose: scoped or document-level hotkey listener wrapper.
- Key symbols: `HotkeyConfig`, `HotkeyContextAttrs`, `HotkeyContext`, `focusable` mode switch, and `onKeyDown` using `checkHotkey()` with Chrome autocomplete-event guard.
- Dependencies/integration: uses `toHTMLElement`, `classNames`, and shared hotkey parsing utilities.
- Risks/study: when `focusable=false`, listeners attach to `document`, so embedding this UI inside a larger host can create hotkey conflicts; redraw is forced after matched callbacks.

## `sources/perfetto/ui/src/widgets/hotkey_glyphs.ts`
- Purpose: render platform-aware visual keycap glyphs from hotkey strings.
- Key symbols: `HotkeyGlyphs`, `KeycapGlyph`, `Keycap`, `glyphForKey/mod/ctrl/alt/shift`, and `parseHotkey()`/`getPlatform()`.
- Dependencies/integration: uses `Icon`, `classForSpacing`, `classNames`, and `hotkey.scss`.
- Risks/study: unknown/invalid hotkeys render as `???`; platform spoofing is supported explicitly for deterministic display/testing.

## `sources/perfetto/ui/src/widgets/icon.scss`
- Purpose: icon-font styling layer for material-style icon glyphs with optional filled and intent variants.
- Key symbols/config: `@layer pf-widgets`, `.pf-icon`, `.pf-filled`, and intent classes mapped from `common.ts`.
- Dependencies/integration: depends on imported typeface/theme mixins like `icon`, `icon-filled`, and `hidden-while-fonts-loading`.
- Risks/study: this is font-based icon rendering, so availability/loading of the font face directly affects UI correctness.

## `sources/perfetto/ui/src/widgets/icon.ts`
- Purpose: thin icon component around an `<i>` tag with icon name as text content.
- Key symbols: `IconAttrs`, `Icon.view()`, `filled`, `intent`, and class synthesis via `classNames(classForIntent(...))`.
- Dependencies/integration: used nearly everywhere across widgets; styling is in `icon.scss`.
- Risks/study: no validation of icon names; caller controls raw icon string.

## `sources/perfetto/ui/src/widgets/linear_progress.scss`
- Purpose: styling and animations for a thin indeterminate linear progress bar.
- Key symbols/config: `.pf-linear-progress`, modifier `.pf-linear-progress--anim`, and `indeterminate`/`indeterminate-short` keyframes using pseudo-elements.
- Dependencies/integration: consumed by `LinearProgress`.
- Risks/study: implemented as a 1px-high overlay with `margin-bottom: -1px`, so stacking with adjacent borders is intentional and fragile.

## `sources/perfetto/ui/src/widgets/linear_progress.ts`
- Purpose: lightweight wrapper exposing progress-bar state as a component.
- Key symbols: `LinearProgressAttrs.state` and `LinearProgress.view()` which conditionally adds the animation class.
- Dependencies/integration: depends on `classNames`, `HTMLAttrs`, and `linear_progress.scss`.
- Risks/study: only supports `'none'` and `'indeterminate'`; there is no determinate percentage mode here.

## `sources/perfetto/ui/src/widgets/menu.scss`
- Purpose: styling for menus, dividers, titles, items, and popup-menu padding behavior.
- Key symbols/config: `.pf-menu`, `.pf-menu-item`, left/right icon slots, active/disabled states, and divider cleanup selectors.
- Dependencies/integration: class names match `Menu`, `MenuItem`, `MenuDivider`, `MenuTitle`, and `PopupMenu`.
- Risks/study: divider suppression relies on advanced selectors like `:has`, which assume browser support consistent with the target UI environment.

## `sources/perfetto/ui/src/widgets/menu.ts`
- Purpose: menu primitives plus popup-menu composition and nested submenu support.
- Key symbols: `MenuItemAttrs`, `MenuItem.renderNested()/renderSingle()`, `MenuDivider`, `MenuTitle`, `Menu`, and `PopupMenu`.
- Dependencies/integration: uses `Popup`, `PopupPosition`, `Icon`, `classNames`, `hasChildren`, and `Popup.DISMISS_POPUP_GROUP_CLASS`.
- Risks/study: `MenuItem` defaults `closePopupOnClick` differently for leaf vs nested items; nested menus are recursively built with `PopupMenu`, so popup grouping semantics matter.

## `sources/perfetto/ui/src/widgets/middle_ellipsis.scss`
- Purpose: layout styling for middle-ellipsis text, splitting left and right fragments into separate spans.
- Key symbols/config: `.pf-middle-ellipsis`, `.pf-middle-ellipsis-left`, `.pf-middle-ellipsis-right`, `.pf-middle-ellipsis-extras`.
- Dependencies/integration: paired with `MiddleEllipsis`.
- Risks/study: CSS assumes the right fragment should never shrink; truncation pressure is pushed entirely onto the left fragment.

## `sources/perfetto/ui/src/widgets/middle_ellipsis.ts`
- Purpose: display long strings with preserved suffix and ellipsis in the middle rather than at the end.
- Key symbols: `MiddleEllipsisAttrs`, `replaceLeadingTrailingSpacesWithNbsp()`, and `MiddleEllipsis.view()` splitting `text` into left/right by `endChars`.
- Dependencies/integration: relies on `middle_ellipsis.scss`; optional children can append extra inline content.
- Risks/study: the component trims the original text before splitting, so outer whitespace is normalized except for replacement with NBSP inside the rendered fragments.

## `sources/perfetto/ui/src/widgets/modal.scss`
- Purpose: fullscreen/nested modal backdrop/dialog styling plus fade animations and utility blocks for logs/textareas.
- Key symbols/config: `modalFadeIn`, `modalFadeOut`, `.pf-modal-backdrop`, `.pf-modal-dialog`, `-valign-top`, and helper classes like `.pf-modal-logs`.
- Dependencies/integration: expected by `Modal` and `showModal()` flows.
- Risks/study: backdrop/dialog classes are prefixed `pf-`, which matters because close-on-backdrop logic in `modal.ts` checks class names.

## `sources/perfetto/ui/src/widgets/modal.ts`
- Purpose: modal dialog system with both singleton fullscreen API (`showModal`/`closeModal`) and component-level nested usage.
- Key symbols: `ModalAttrs`, `ModalButton`, `Modal`, lifecycle hooks for fade-out (`onbeforeremove`) and focus, global `currentModal`, `maybeRenderFullscreenModalDialog()`, `showModal()`, `closeModal()`, `getCurrentModalKey()`.
- Dependencies/integration: uses deferred promises, `Icon`, `Button`, `Intent`, and `modal.scss`.
- Risks/study: `onBackdropClick()` checks for class `modal-backdrop`, but the rendered/scss class is `pf-modal-backdrop`, so outside-click dismissal looks broken; the tag selector string uses `[aria-model]` instead of `aria-modal`; direct `<Modal content=...>` usage would not render `attrs.content` because `Modal.view()` reads `vnode.children`.

## `sources/perfetto/ui/src/widgets/multiselect.scss`
- Purpose: styling for a multiselect panel, generic scrollable list, search bar, sticky header, and fixed-size panel behavior.
- Key symbols/config: `.pf-list`, `.pf-multi-select-fixed-size`, `.pf-multiselect-panel`, `.pf-multiselect-header`, `.pf-multiselect-container`.
- Dependencies/integration: only SCSS is shown here, so integration is through class-name contracts with an unseen TS component.
- Risks/study: without the companion implementation, only layout intent is visible; sticky header behavior depends on being inside a scrollable ancestor rendered by the missing component.
