# Research: sources/flex/src/tables_shared.c

## Purpose
This file provides a tiny shared helper used by both the flex generator and generated scanner-side code to compute the flattened integer length of a serialized table payload.

## Important APIs/Data Structures
- Shared helper:
  - `yytbl_calc_total_len(const struct yytbl_data *tbl)`
- Compile-mode adaptation:
  - conditional `FLEX_SCANNER`/`yyskel_static` handling so the same source can be compiled or embedded into skeleton code

## Control Flow
1. Callers provide a `struct yytbl_data`.
2. The helper multiplies `td_lolen` by `td_hilen` when the table is multidimensional.
3. For `YYTD_ID_TRANSITION`, it doubles the count because serialized transition entries contain two integers per element.
4. The result is returned as the flat integer count used by serializers or readers.

## Dependencies
- In normal generator builds it includes `flexdef.h` and `tables.h`.
- In scanner/skeleton builds it is included with alternate macro definitions so the same logic can be emitted into generated code.

## Integration Points
- Used by `tables.c` for writing and compressing tables.
- Shared with generated scanner support through the dual-use include strategy described in comments and macros.

## Risks
- The dual-use design means preprocessor environment matters; incorrect `FLEX_SCANNER`/`yyskel_static` setup could create linkage or visibility problems.
- The `YYTD_ID_TRANSITION` special case must stay aligned with the table format declared in `tables_shared.h`.

## Test/Build Signals
- Table serialization and verification flows are the runtime signals.
- Build-system signal is the ability to compile this logic in both generator and skeleton contexts without duplicate-definition issues.
