# Research: sources/cmake/Source/CursesDialog/form/frm_def.c

## Purpose
Implements default form allocation, form-to-field connection logic, field sorting by position, page-boundary computation, and public form creation/destruction APIs.

## Important APIs/Data Structures
Defines `default_form` and `_nc_Default_Form`, plus private helpers `Insert_Field_By_Position(...)`, `Disconnect_Fields(...)`, `Connect_Fields(...)`, and `Associate_Fields(...)`. Public APIs are `new_form(...)`, `free_form(...)`, `set_form_fields(...)`, `form_fields(...)`, and `field_count(...)`.

## Control Flow
`Connect_Fields(...)` validates that all fields are unconnected, counts pages based on `_NEWPAGE`, stores the parent `FORM*` on each field, allocates page metadata, computes overall form dimensions, and sorts each page’s fields into a circular spatial order. `Associate_Fields(...)` then selects the first active field via `form_driver(form, FIRST_ACTIVE_MAGIC)`, while the public constructors/destructors wrap this lifecycle with allocation and cleanup.

## Dependencies
Depends on `form.priv.h`, the `FIELD` and `FORM` layouts from `form.h`, and `form_driver(...)` from the broader bundled library. It also depends on page semantics from `fld_page.c` and connection invariants respected by `free_field(...)`.

## Integration Points
Every C++ form in `CursesDialog` eventually calls `new_form(...)` with its field array, making this file central to all widget posting and navigation. `cmCursesMainForm` in particular relies on page sorting and `field->index` assignment for its own field-array arithmetic.

## Risks
This code owns several fragile invariants at once: field connection, page grouping, sorted-order rings, dimension calculation, and initial current-field selection. Bugs here can cascade into broken navigation, wrong page counts, or invalid current-field pointers across the whole UI.

## Test/Build Signals
High-value runtime tests include multi-page forms, spatially unsorted input field arrays, empty/null field arrays, and reconnecting forms with different field sets. The normal `ccmake` UI heavily exercises this code path during every render and repost.
