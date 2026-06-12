# Research: sources/gcc/libgcc/config/xtensa/ieee754-df.S

## Purpose
This file implements Xtensa double-precision IEEE-754 runtime routines in assembly, including arithmetic, comparisons, integer conversions, format conversion, and optional hardware-assisted reciprocal/sqrt families.

## Important APIs/Data Structures
Major exported APIs include `__negdf2`, `__adddf3`, `__subdf3`, `__muldf3`, `__divdf3`, comparison helpers such as `__eqdf2`, `__gtdf2`, `__ledf2`, `__gedf2`, `__ltdf2`, and `__unorddf2`, conversion helpers such as `__fixdfsi`, `__fixdfdi`, `__fixunsdfsi`, `__fixunsdfdi`, `__floatsidf`, `__floatdidf`, `__truncdfsf2`, and `__extendsfdf2`, and optional `__ieee754_sqrt`, `__recipdf2`, and `__rsqrtdf2`. The key "data structure" is the register-level decomposition of doubles into `xh/xl` and `yh/yl`, with exponent and mantissa fields extracted and repacked manually.

## Control Flow
The file is laid out carefully to satisfy short Xtensa branch ranges and says so explicitly. Arithmetic routines first classify operands into NaN, infinity, zero, normal, or subnormal cases; then they normalize mantissas, perform integer-style add/subtract/multiply/divide sequences with sticky/guard bits, round to even, and finally handle overflow, underflow, or subnormal packing.

Multiplication and division each have multiple feature-dependent paths. `__muldf3` can use 32-bit high-half multiply instructions, a 16-bit chunked software multiplication strategy, or helper-call fallbacks for targets without multiply hardware. `__divdf3` either uses DFP instructions when `XCHAL_HAVE_DFP_DIV` is available or performs a bit-at-a-time 52-bit mantissa division with explicit rounding and subnormal handling.

## Dependencies
This file depends on Xtensa hardware feature macros such as `XCHAL_HAVE_MUL32_HIGH`, `XCHAL_HAVE_DFP_DIV`, `XCHAL_HAVE_DFP_SQRT`, `XCHAL_HAVE_DFP_RECIP`, and `XCHAL_HAVE_DFP_RSQRT`. It also depends on helper macros and leaf-function conventions defined in the including `lib1funcs.S`, rather than being fully standalone.

## Integration Points
`ieee754-df.S` is not compiled on its own; `sources/gcc/libgcc/config/xtensa/lib1funcs.S` includes it directly. Together they provide the soft-float and mixed-hardware runtime that Xtensa GCC emits when double-precision helpers are needed.

## Risks
The file is dense, branch-range-sensitive, and split across many hardware-feature configurations, so maintenance mistakes are easy. Rounding, NaN propagation, subnormal normalization, and CALL0-vs-windowed helper usage are all correctness-critical and nontrivial.

## Test/Build Signals
The comment about branch displacement is a major build signal: even small edits can force assembler relaxations and change control flow shape. Real verification requires broad floating-point regression coverage across arithmetic, comparisons, conversions, exceptional values, and hardware-feature combinations.
