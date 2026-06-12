# Research: sources/cmake/Source/CursesDialog/form/fld_move.c

## Purpose
Implements relocation of disconnected fields within a form’s subwindow coordinate system.

## Important APIs/Data Structures
`move_field(FIELD*, int frow, int fcol)` is the only API. It updates the `frow` and `fcol` members when the field is not currently connected to a form.

## Control Flow
The function validates the field pointer and non-negative coordinates, rejects connected fields with `E_CONNECTED`, and otherwise updates the stored origin values in place.

## Dependencies
Depends on `form.priv.h` and the `FIELD` layout. Connection status is inferred from `field->form`.

## Integration Points
`cmCursesWidget::Move(...)` uses this API heavily when `cmCursesMainForm::Render()` repaginates and repositions fields before posting the form. It is therefore on the hot path for every redraw and resize.

## Risks
Because connected fields cannot be moved, higher-level code must respect the disconnect/repost lifecycle. Any attempt to move posted fields directly would fail and could leave UI layout stale if the caller ignores the return code.

## Test/Build Signals
Runtime checks should confirm repositioning works before posting and is rejected after connection. `ccmake` redraws and page changes provide good indirect coverage.
