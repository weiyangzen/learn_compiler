# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bmi2-check.h

## Purpose
This header is the shared runnable harness for the PowerPC BMI2 compatibility tests.

## Important APIs/Data Structures
- Defined entry points: `__attribute__`, `main`.
- Key builtins/intrinsics: None in this file.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
This file serves mainly as a shared helper or include and has no standalone runtime path of interest.

## Dependencies
Headers: `stdio.h`, `stdlib.h`.

## Integration Points
Other translation units integrate with this header by defining `bmi_test()` or `bmi2_test()` and reusing the shared `main`/`do_test` harness.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: helper/include source.
