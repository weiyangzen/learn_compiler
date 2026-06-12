# Research: sources/gcc/libgcc/config/xtensa/ieee754-sf.S

## Purpose
This file implements the single-precision IEEE-754 helper suite for Xtensa. It mirrors the double-precision file at smaller width, covering arithmetic, comparisons, integer conversions, and optional hardware-assisted reciprocal/sqrt operations.

## Important APIs/Data Structures
Key exported APIs include `__negsf2`, `__addsf3`, `__subsf3`, `__mulsf3`, `__divsf3`, comparison helpers such as `__eqsf2`, `__gtsf2`, `__lesf2`, `__gesf2`, `__ltsf2`, and `__unordsf2`, conversion helpers such as `__fixsfsi`, `__fixsfdi`, `__fixunssfsi`, `__fixunssfdi`, `__floatsisf`, and `__floatdisf`, plus optional `__ieee754_sqrtf`, `__recipsf2`, and `__rsqrtsf2`. Important state lives in registers rather than structs, especially the 32-bit operand fields and exponent/mantissa extractions.

## Control Flow
Like the double-precision file, the code is arranged to keep branch targets in range. Each arithmetic routine first peels off NaN, infinity, zero, and subnormal cases, then normalizes the mantissa, runs an integer-style core algorithm, and rounds to even before repacking the single-precision result.

`__mulsf3` and `__divsf3` each choose between hardware and software paths based on Xtensa feature macros. The software paths use chunked multiplication or bit-at-a-time division for the mantissa, while the optional hardware paths use Xtensa floating-point reciprocal/divide/sqrt primitives followed by refinement sequences.

## Dependencies
The file depends on Xtensa feature macros such as `XCHAL_HAVE_MUL32_HIGH`, `XCHAL_HAVE_FP_DIV`, `XCHAL_HAVE_FP_SQRT`, `XCHAL_HAVE_FP_RECIP`, and `XCHAL_HAVE_FP_RSQRT`. It also assumes helper macros like `leaf_entry`, `leaf_return`, and `do_nsau` are already defined by the including `lib1funcs.S`.

## Integration Points
`sources/gcc/libgcc/config/xtensa/lib1funcs.S` includes this file directly, so it is part of the larger Xtensa libgcc assembly translation unit. GCC-generated soft-float helper calls ultimately land on these symbols.

## Risks
The same maintenance hazards as the double-precision file apply here: short-branch sensitivity, many hardware-feature permutations, and complicated exceptional-value handling. The file also duplicates many ideas from the double-precision implementation, so divergence between the two is a long-term risk.

## Test/Build Signals
The comment about branch displacement is again a strong build-time warning. Meaningful validation comes from single-precision arithmetic and conversion regressions, especially NaN/Inf handling, rounding-to-even behavior, and software-vs-hardware path parity.
