# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-nested-apcs.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/neon-nested-apcs.c` is a GCC testsuite source that exercises Arm NEON handling through __attribute__, main under `run` harness modes.

## Important APIs/data structures
Key headers are none. primary vector or predicate types include none. the file directly exercises intrinsics or helpers such as none. local macro parameters are PI. observable global data includes data, e.

## Control flow
Control flow starts in `main`, which prepares fixture data, calls helper routines __attribute__, main, and uses explicit comparisons or `abort`-style failure paths to validate the result.

## Dependencies
The test depends on DejaGnu effective-target gates arm_neon_hw, compile options "-fno-omit-frame-pointer -mapcs-frame -O", and headers/helpers none. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm NEON support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics. Runtime variants also depend on hardware availability and exact lane ordering, so they can fail because of execution environment constraints rather than a pure compiler regression.

## Test/build signals
Build/run mode is `run` with effective-target gates arm_neon_hw and option fragments arm_neon, "-fno-omit-frame-pointer -mapcs-frame -O". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=0`, `scan-assembler-times=0`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
