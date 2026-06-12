# Research: sources/cmake/Source/CursesDialog/form/fty_alnum.c

## Purpose
`fty_alnum.c` defines the built-in alphanumeric field type. It validates entire field contents and per-character input for fields that must contain only `isalnum` characters and meet a minimum width.

## Important APIs/Data Structures
- Private argument payload: `alnumARG { int width; }`.
- Type lifecycle callbacks: `Make_AlphaNumeric_Type`, `Copy_AlphaNumeric_Type`, `Free_AlphaNumeric_Type`.
- Validation callbacks: `Check_AlphaNumeric_Field`, `Check_AlphaNumeric_Character`.
- Exported type instance: `FIELDTYPE *TYPE_ALNUM`.

## Control Flow
- `Make_AlphaNumeric_Type` allocates and fills `alnumARG` from varargs.
- `Copy_AlphaNumeric_Type` heap-copies the argument block.
- `Check_AlphaNumeric_Field` trims leading spaces, consumes a contiguous alphanumeric token, requires any remaining characters to be spaces, and enforces `length >= width`.
- `Check_AlphaNumeric_Character` admits only `isalnum(c)`.
- The static `typeALNUM` structure wires these callbacks into the form type system.

## Dependencies
- Includes `form.priv.h`.
- Uses `malloc`, `free`, `field_buffer`, `isalnum`, and the `FIELDTYPE` layout.

## Integration Points
- `frm_driver.c` calls the character checker during live typing and the field checker during validation.
- Applications install this type through the exported `TYPE_ALNUM` pointer.

## Risks
- Width is a minimum content length, not field width; callers can easily misread the contract.
- Validation only accepts a single trimmed token plus trailing spaces, so embedded whitespace is always invalid.

## Test/Build Signals
- No conditional compilation.
- Good checks include short strings, trailing-space normalization, rejected punctuation, and consistency between character-level and field-level validation.
