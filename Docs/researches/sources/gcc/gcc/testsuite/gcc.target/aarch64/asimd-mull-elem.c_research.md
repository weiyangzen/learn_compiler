# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/asimd-mull-elem.c

## Purpose
This vectorization test checks that scalar-by-element multiplies are lowered to AdvSIMD lane-multiply instructions instead of scalarizing the loop. It covers both integer and floating-point loops with an explicit `+nosve` target to keep the backend on AdvSIMD.

## Important APIs/Data Structures
Important functions are `s_mult_i` and `s_mult_f`, each operating on arrays and a scalar multiplier. `<arm_neon.h>` is included for the target context, but the source itself is plain C loops intended for vectorization. Headers/templates referenced: `<arm_neon.h>`. Locally visible functions: `s_mult_i`; `s_mult_f`.

## Control Flow
Each function iterates over 16 elements and multiplies `a[x]` by scalar `b`, storing into `res[x]`. The `dg-final` checks scan the assembly for `mul v?.4s, v?.4s, v?.s[0]` and the floating-point `fmul` analogue exactly four times, showing lane-element vectorization across the full loop.

## Dependencies
Dependencies are the vectorizer effective-target gates, `-Ofast`, and the `#pragma GCC target "+nosve"` directive. Target features are also adjusted locally with `#pragma GCC target`.

## Integration Points
It integrates with GCC's loop vectorizer and the AArch64 AdvSIMD code generator for scalar-broadcast lane operands.

## Risks
Vectorization profitability or SVE-preference changes could alter the chosen representation and fail the instruction-count assertions.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-require-effective-target vect_int } */`; `/* { dg-require-effective-target vect_float } */`; `/* { dg-options "-Ofast" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times {\s+mul\tv[0-9]+\.4s, v[0-9]+\.4s, v[0-9]+\.s\[0\]} 4 } } */`; `/* { dg-final { scan-assembler-times {\s+fmul\tv[0-9]+\.4s, v[0-9]+\.4s, v[0-9]+\.s\[0\]} 4 } } */`.
