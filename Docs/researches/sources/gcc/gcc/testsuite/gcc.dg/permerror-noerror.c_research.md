# Research: sources/gcc/gcc/testsuite/gcc.dg/permerror-noerror.c

## Purpose
Emulates the practical effect of `-fpermissive` using explicit `-Wno-error=` switches for each permerror family.

## Important APIs/Data Structures
- Key callable symbols: `implicit_function_declaration`, `implicit_int_3`, `missing_parameter_type`, `int_conversion_1`, `f2`, `int_conversion_2`, `f3`, `incompatible_pointer_types`, `f4`, `return_mismatch_1`.

## Control Flow
The functions are just containers for representative diagnostics. GCC parses the same family of implicit declarations, pointer/int conversions, incompatible pointers, and return mismatches under different option regimes, and the file checks whether they surface as errors, warnings, or nothing.

## Dependencies
- Key harness options: `-std=gnu17 -Wno-error=implicit-function-declaration -Wno-error=implicit-int -Wno-error=int-conversion -Wno-error=incompatible-pointer-types -Wno-error=return-mismatch -Wno-error=declaration-missing-parameter-type`.

## Integration Points
- Integration point: the warning-to-permerror policy layer that maps front-end diagnostics to warnings or errors under different options.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 30 warnings.
