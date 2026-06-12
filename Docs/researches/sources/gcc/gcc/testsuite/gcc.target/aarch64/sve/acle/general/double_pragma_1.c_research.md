# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/double_pragma_1.c

## Purpose
Negative/diagnostic test that checks GCC reports the expected ACLE or pragma diagnostics instead of miscompiling or crashing.

## Important APIs/Data Structures
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- The semantic “success” path is compilation producing the annotated diagnostics at the marked source locations rather than executing the code.

## Dependencies
- Target pragmas request ACLE headers/features through: `arm_sve.h`, `arm_sve.h`.
- DejaGnu contract: dg-do compile; dg-options ""; dg-error "duplicate definition of 'arm_sve.h'".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Validates pragma-based feature enabling, so it sits at the intersection of parsing, target feature gating, and ACLE header exposure.

## Risks
- Diagnostic wording/location checks can fail after frontend refactors that preserve behavior but alter exact messages or note placement.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: default options / empty `dg-options` override.
