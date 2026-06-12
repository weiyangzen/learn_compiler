# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-frint-no-inexact.c

## Purpose
This file retests the floating-point rounding builtins from `vect-frint.c` under `-fno-fp-int-builtin-inexact`. It ensures GCC avoids LASX/LSX rounding instructions that could raise `FE_INEXACT` when the language contract forbids that behavior.

## Important APIs/Data Structures
- The effective function bodies come from `#include "vect-frint.c"`.
- Local value lies in the altered compiler flag and the many `scan-assembler` / `scan-assembler-not` checks.

## Control Flow
- After preprocessing, all `test_x_*` and `test_y_*` functions from `vect-frint.c` are compiled.
- The no-inexact setting should force some builtins to call libm entry points instead of vector rounding instructions.

## Dependencies
- `vect-frint.c` in the same directory, which defines the loop bodies.
- `-O2 -mabi=lp64d -mdouble-float -fno-math-errno -fno-fp-int-builtin-inexact -mlasx -mcmodel=normal`.

## Integration Points
- Option-variant companion to `vect-frint.c`.
- Tests semantic constraints on builtin lowering under LASX rather than simple instruction availability.

## Risks
- Because the file depends on an included sibling, changes to `vect-frint.c` directly alter the scope here.
- The test is sensitive to library call naming and exact instruction choice.

## Test/Build Signals
- Positive checks for `bl %plt(ceil)`, `floor`, `nearbyint`, `round`, `roundeven`, and `trunc` entry points.
- Negative checks forbidding LASX/LSX rounding instructions where inexact exceptions would violate the option.
- Compile-only.
