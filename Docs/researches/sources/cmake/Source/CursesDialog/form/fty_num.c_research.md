# Research: sources/cmake/Source/CursesDialog/form/fty_num.c

## Purpose
`fty_num.c` implements floating-point numeric validation with optional range checks, precision formatting, and locale-aware decimal-point handling.

## Important APIs/Data Structures
- Private payload: `numericARG { int precision; double low; double high; struct lconv *L; }`.
- Lifecycle callbacks: `Make_Numeric_Type`, `Copy_Numeric_Type`, `Free_Numeric_Type`.
- Validation callbacks: `Check_Numeric_Field`, `Check_Numeric_Character`.
- Exported type pointer: `TYPE_NUMERIC`.

## Control Flow
- `Make_Numeric_Type` captures precision/bounds and, when available, caches `localeconv()`.
- `Check_Numeric_Field` trims spaces, accepts an optional sign, consumes digits, optionally consumes a locale decimal separator and following digits, rejects non-space trailing characters, converts with `atof`, applies range checks when `low < high`, then normalizes the field with `snprintf("%.*f", ...)` and `set_field_buffer`.
- `Check_Numeric_Character` allows digits, `+`, `-`, and the decimal separator.

## Dependencies
- Includes `form.priv.h` and optionally `<locale.h>`.
- Uses `field_buffer`, `set_field_buffer`, `isdigit`, `localeconv`, `atof`, and `snprintf`.

## Integration Points
- Integrated through the same `FIELDTYPE` validation and live-character filtering used by `frm_driver.c`.
- Like the integer type, accepted values are rewritten into a canonical formatted representation.

## Risks
- Both validation functions reference `L` directly rather than `argn->L`; from this source alone that looks like either a hidden macro dependency or a likely compile defect.
- `atof` provides no explicit overflow/error reporting.
- Precision formatting can rewrite user input aggressively, including trailing zeros.

## Test/Build Signals
- Build sensitivity depends on locale support macros and the unresolved `L` reference.
- Regression cases should cover signed input, locale decimal separators, range enforcement, canonical formatting, and compilation under both locale-enabled and locale-disabled configurations.
