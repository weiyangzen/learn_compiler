# Research: sources/gcc/libgcc/config/rs6000/floattikf-sw.c

## Purpose
Implements software conversion from signed 128-bit integer to IEEE quad on PPC64.

## Important APIs/data structures
- Exports `__floattikf_sw`.
- Uses soft-fp macros `FP_FROM_INT_Q`, `FP_PACK_RAW_Q`, `FP_INIT_ROUNDMODE`, and `FP_HANDLE_EXCEPTIONS`.

## Control flow
- Initializes round mode state, converts the signed integer into a soft-fp quad object, packs it into `TFtype`, handles exceptions, and returns.

## Dependencies
- Requires `_ARCH_PPC64`.
- Includes `soft-fp.h` and `quad-float128.h`.

## Integration points
- Software counterpart for float128 conversion from signed 128-bit integers, used directly or through ifunc dispatch.

## Risks
- Rounding behavior and exception semantics derive from the soft-fp library and must match compiler expectations.

## Test/build signals
- Strong tests include exact powers of two, signed extremes, and values that require rounding in the quad mantissa.

