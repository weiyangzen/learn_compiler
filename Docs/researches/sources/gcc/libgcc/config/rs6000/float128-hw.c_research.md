# Research: sources/gcc/libgcc/config/rs6000/float128-hw.c

## Purpose
Provides direct hardware-backed IEEE-128 arithmetic, comparison, and conversion helpers for PowerPC systems compiled with float128 instruction support.

## Important APIs/data structures
- Exports `_hw` variants such as `__addkf3_hw`, `__divkf3_hw`, `__eqkf2_hw`, `__extendkftf2_hw`, and `__trunctfkf2_hw`.
- Uses `TFtype`, `IBM128_TYPE`, and conversion macros from `quad-float128.h`.

## Control flow
- Most helpers are one-line hardware operations or casts.
- Comparison helpers implement libgcc's integer-return comparison conventions, including distinct NaN return codes for `__gekf2_hw` and `__lekf2_hw`.
- IBM128 conversion helpers delegate to macro conversions.

## Dependencies
- Requires `__FLOAT128_HARDWARE__`.
- Includes `soft-fp.h` and `quad-float128.h`.

## Integration points
- Forms the hardware side selected by `float128-ifunc.c` on POWER9+ systems with IEEE-128 support.

## Risks
- ABI compatibility depends on returning exactly the libgcc comparison sentinel values expected by the compiler.
- These wrappers assume hardware instructions and compiler code generation are both available and consistent.

## Test/build signals
- Build should only occur in hardware-enabled configurations.
- Tests should compare `_hw` and `_sw` behavior, especially for NaNs and IBM128 conversion round trips.

