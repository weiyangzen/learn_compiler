# Research: sources/gcc/gcc/testsuite/gcc.dg/permerror-default.c

## Purpose
Baseline overview test for C permerrors in GNU17 mode, covering implicit declarations, int/pointer conversions, incompatible pointer types, and return mismatches.

## Important APIs/Data Structures
- Key callable symbols: `implicit_function_declaration`, `implicit_int_3`, `missing_parameter_type`, `int_conversion_1`, `f2`, `int_conversion_2`, `f3`, `incompatible_pointer_types`, `f4`, `return_mismatch_1`.

## Control Flow
The functions are just containers for representative diagnostics. GCC parses the same family of implicit declarations, pointer/int conversions, incompatible pointers, and return mismatches under different option regimes, and the file checks whether they surface as errors, warnings, or nothing.

## Dependencies
- Key harness options: `-std=gnu17`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/permerror-fpermissive-nowarning.c`, `sources/gcc/gcc/testsuite/gcc.dg/permerror-nowarning.c`, `sources/gcc/gcc/testsuite/gcc.dg/permerror-system.c`.
- Integration point: the warning-to-permerror policy layer that maps front-end diagnostics to warnings or errors under different options.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 30 errors.
