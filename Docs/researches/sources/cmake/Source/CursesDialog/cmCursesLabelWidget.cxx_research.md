# Research: sources/cmake/Source/CursesDialog/cmCursesLabelWidget.cxx

## Purpose
Implements a read-only widget used for cache-entry labels and other static text in the curses UI. It wraps a form field but disables editing and activation so the field behaves like display-only metadata.

## Important APIs/Data Structures
The constructor disables `O_EDIT`, `O_ACTIVE`, and `O_STATIC` on the inherited `FIELD*`, then seeds the field buffer with the provided label text through `SetValue(name)`. `HandleInput(...)` always returns `false`.

## Control Flow
Construction allocates the field in the base class, configures it as non-editable/non-active, and writes the label. During interaction the widget never consumes input, so parent-level navigation continues unhindered.

## Dependencies
Depends on the base `cmCursesWidget` implementation and the bundled form option APIs. It uses no `cmStateEnums` type tag changes, because the label is mostly a display companion to some other entry widget.

## Integration Points
`cmCursesMainForm` composes labels alongside new-entry markers and editable fields inside `cmCursesCacheEntryComposite`. `UpdateStatusBar()` later inspects label field buffers to resolve the current cache key and help text.

## Risks
Because labels are represented as normal fields, index arithmetic in the main form assumes the three-field grouping stays stable. If label options changed and labels became active, navigation and status-bar lookup logic could break.

## Test/Build Signals
Runtime validation is visual and behavioral: labels should render, highlight with the current row, and never enter edit mode. Build signals are minimal because the file uses only standard form operations.
