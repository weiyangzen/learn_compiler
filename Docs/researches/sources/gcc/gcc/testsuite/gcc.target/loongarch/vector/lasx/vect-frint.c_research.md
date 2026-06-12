# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-frint.c

## Purpose
This compile-only test verifies lowering of floating-point rounding builtins to scalar LSX and 256-bit LASX instructions where permitted. It covers ceil, floor, nearbyint, rint, round, roundeven, and trunc on both `float` and `double` arrays.

## Important APIs/Data Structures
- Global arrays `x`, `y`, `out_x`, and `out_y`.
- Macro `TEST(op, N, func)` generates a loop that applies one builtin to each element.
- Assembly checks target `vfrintr*` and `xvfrintr*` instruction families and required fallback library calls.

## Control Flow
- Each generated function loops over either 4/8 `float` elements or 2/4 `double` elements and stores the builtin result.
- GCC is expected to choose vector instructions for operations with matching semantics and library calls where no exact instruction exists or where `nearbyint` semantics differ.

## Dependencies
- Builtin math functions and LASX compilation.
- `-O2 -mabi=lp64d -mdouble-float -fno-math-errno -ffp-int-builtin-inexact -mlasx -mcmodel=normal`.

## Integration Points
- Exercises middle-end builtin expansion plus LoongArch vector/scalar FP instruction selection.
- Baseline companion for `vect-frint-no-inexact.c`.

## Risks
- Instruction and library-call expectations are policy-heavy and may require updates if builtin semantics handling changes.
- Since it is compile-only, actual runtime FP exception behavior is inferred from instruction choice rather than measured.

## Test/Build Signals
- Positive scans for `vfrintrp/m/ne/z` and `xvfrintrp/m/ne/z`.
- `nearbyint` is expected to remain a PLT call while `rint` uses instructions.
- `round` is expected to call the library because no corresponding instruction exists.
