# Research: sources/gcc/gcc/testsuite/gcc.target/arm/negscc_restrict_it.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/negscc_restrict_it.c` is a GCC testsuite source that exercises Arm target handling through __attribute__, main under `run` harness modes.

## Important APIs/data structures
Key headers are none. primary vector or predicate types include none. the file directly exercises intrinsics or helpers such as none. compiler builtins used directly include __builtin_abort.

## Control flow
Control flow starts in `main`, which prepares fixture data, calls helper routines __attribute__, main, and uses explicit comparisons or `abort`-style failure paths to validate the result.

## Dependencies
The test depends on DejaGnu effective-target gates arm_thumb2_ok, compile options "-mthumb -O2 -mrestrict-it", and headers/helpers none. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm target support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics. Runtime variants also depend on hardware availability and exact lane ordering, so they can fail because of execution environment constraints rather than a pure compiler regression.

## Test/build signals
Build/run mode is `run` with effective-target gates arm_thumb2_ok and option fragments "-mthumb -O2 -mrestrict-it". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=0`, `scan-assembler-times=0`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
