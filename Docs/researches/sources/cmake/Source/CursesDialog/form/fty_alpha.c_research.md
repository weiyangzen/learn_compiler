# Research: sources/cmake/Source/CursesDialog/form/fty_alpha.c

## Purpose
`fty_alpha.c` is the alphabetic-only counterpart to `TYPE_ALNUM`. It restricts content to `isalpha` characters and enforces a minimum length.

## Important APIs/Data Structures
- Private payload: `alphaARG { int width; }`.
- Lifecycle callbacks: `Make_Alpha_Type`, `Copy_Alpha_Type`, `Free_Alpha_Type`.
- Validation callbacks: `Check_Alpha_Field`, `Check_Alpha_Character`.
- Exported type pointer: `TYPE_ALPHA`.

## Control Flow
- Argument creation/copy/free mirrors `fty_alnum.c`.
- `Check_Alpha_Field` trims leading spaces, consumes one contiguous alphabetic run, accepts only trailing spaces after that run, and requires the run to be at least `width` characters.
- `Check_Alpha_Character` permits only `isalpha(c)`.

## Dependencies
- Includes `form.priv.h`.
- Uses `field_buffer`, `isalpha`, `malloc`, `free`, and `FIELDTYPE`.

## Integration Points
- Hooks into `frm_driver.c` through the standard `FIELDTYPE` callbacks.
- Intended for application-facing `set_field_type` style integration via `TYPE_ALPHA`.

## Risks
- Locale-specific alphabetic behavior depends on the C library’s `isalpha`.
- Spaces inside the significant text are not allowed even if the field visually contains multiple words.

## Test/Build Signals
- Straightforward build path.
- Regression checks should compare accepted letters, rejected digits/punctuation, and minimum-width enforcement.
