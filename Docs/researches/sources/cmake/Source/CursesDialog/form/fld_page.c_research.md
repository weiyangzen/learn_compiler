# Research: sources/cmake/Source/CursesDialog/form/fld_page.c

## Purpose
Implements marking and querying whether a field begins a new page within a form.

## Important APIs/Data Structures
The public APIs are `set_new_page(FIELD*, bool)` and `new_page(const FIELD*)`. They manipulate the `_NEWPAGE` bit in `field->status`.

## Control Flow
`set_new_page(...)` normalizes the field, rejects connected fields, and sets or clears the `_NEWPAGE` flag. `new_page(...)` normalizes the field and returns whether that bit is present.

## Dependencies
Depends on `form.priv.h` for `_NEWPAGE`, normalization helpers, and ETI return codes. The page flag is consumed later by form-connection and driver logic.

## Integration Points
`cmCursesWidget::Move(...)` calls `set_new_page(...)` while `cmCursesMainForm::Render()` paginates visible entries. The main form also reads `new_page(...)` to decide whether field navigation should jump across pages.

## Risks
The flag can only be changed while disconnected, so callers must rebuild/post forms in the correct sequence. Page-boundary errors propagate into navigation and status-bar page counts quickly.

## Test/Build Signals
Indirect runtime coverage is strong in `ccmake`, where page creation and page-wise navigation depend on this flag. Build verification is straightforward.
