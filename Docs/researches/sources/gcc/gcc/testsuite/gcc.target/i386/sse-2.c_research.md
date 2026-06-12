# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-2.c

## Purpose
This compile-only SSE test exercises a dense expression tree around `_mm_rsqrt_ps` and absolute-value masking, serving as a regression for optimizer handling of chained vector math intrinsics.

## Important APIs/Data Structures
Important objects are constant vectors `v_sign`, `v_half`, and `v_one`; helper `insn_ABS`; and function `voodoo(__m128 a)`.

## Control Flow
`voodoo` computes `x = abs(a)`, then `y = rsqrt(x)`, and finally refines `y` through a long expression combining multiply, subtract, add, and zero-vector operations. There are no explicit assertions; successful compilation is the signal.

## Dependencies
It depends on `<xmmintrin.h>` and SSE vector builtin lowering.

## Integration Points
The file stresses optimizer expression simplification and register allocation on a nontrivial intrinsic expression without involving runtime harnesses.

## Risks
Because there are no assembly scans or runtime checks, the test only catches compile-time or gross optimizer regressions. Its long single-expression style can also be hard to maintain.

## Test/Build Signals
Success is compile-only completion at `-O3 -msse`.
