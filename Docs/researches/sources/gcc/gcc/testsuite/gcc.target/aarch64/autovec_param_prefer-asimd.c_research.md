# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/autovec_param_prefer-asimd.c

## Purpose
This file is an option-acceptance smoke test for `aarch64-autovec-preference` / `-mautovec-preference`. The empty `foo` body is intentional; the test exists to verify that the selected spelling of the option is accepted for this translation unit.

## Important APIs/Data Structures
The only function is `foo(void)`. There are no data structures or runtime APIs involved. Locally visible functions: `foo`.

## Control Flow
Compilation should simply parse the file and the attached option. If the option spelling or accepted values regress, the test fails before any meaningful code generation happens.

## Dependencies
Its dependency is the target-option parser. The distinction between `_2` and non-`_2` variants is the front-end spelling being tested (`--param` versus `-mautovec-preference`). DejaGnu target filters make the test architecture-sensitive.

## Integration Points
It integrates with the command-line option layer for AArch64 vectorization preferences rather than with the vectorizer itself.

## Risks
Because there is no code body pressure, this only guards parser acceptance, not behavioral correctness of the chosen preference.

## Test/Build Signals
Target/options gates: `/* { dg-options "--param aarch64-autovec-preference=prefer-asimd" } */`.
