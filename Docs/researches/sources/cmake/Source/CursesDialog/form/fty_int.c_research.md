# Research: sources/cmake/Source/CursesDialog/form/fty_int.c

## Purpose
`fty_int.c` defines the built-in integer field type. It validates signed decimal integers, enforces optional bounds, and rewrites accepted values using a configured precision.

## Important APIs/Data Structures
- Private payload: `integerARG { int precision; long low; long high; }`.
- Lifecycle callbacks: `Make_Integer_Type`, `Copy_Integer_Type`, `Free_Integer_Type`.
- Validation callbacks: `Check_Integer_Field`, `Check_Integer_Character`.
- Exported type pointer: `TYPE_INTEGER`.

## Control Flow
- `Check_Integer_Field` trims leading spaces, accepts an optional leading `-`, consumes digits, rejects any non-space tail, converts with `atol`, optionally enforces `low <= value <= high` when `low < high`, then normalizes the buffer with `snprintf("%.*ld", ...)` plus `set_field_buffer`.
- `Check_Integer_Character` allows digits and `-` only.

## Dependencies
- Includes `form.priv.h`.
- Uses `field_buffer`, `set_field_buffer`, `isdigit`, `atol`, `snprintf`, `malloc`, and `free`.

## Integration Points
- Called by `frm_driver.c` during live typing and field validation.
- The normalized write-back path means accepted integer fields can change formatting after validation.

## Risks
- `precision` controls formatting width semantics through `"%.*ld"`, which can be surprising because it pads with zeros rather than limiting digits.
- The character filter does not allow `+`, but the field parser also does not accept `+`, so this is internally consistent but stricter than some integer parsers.
- Overflow handling is delegated entirely to `atol`, with no explicit error check.

## Test/Build Signals
- Useful cases are negative numbers, range rejection, zero-padding from precision, and overflow-adjacent inputs.
