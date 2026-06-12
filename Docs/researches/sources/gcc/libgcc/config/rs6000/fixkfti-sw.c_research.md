# Research: sources/gcc/libgcc/config/rs6000/fixkfti-sw.c

## Purpose
Implements software conversion from IEEE quad to signed 128-bit integer on PPC64.

## Important APIs/data structures
- Exports `__fixkfti_sw`.
- Uses soft-fp macros `FP_DECL_EX`, `FP_DECL_Q`, `FP_UNPACK_RAW_Q`, `FP_TO_INT_Q`, and `FP_HANDLE_EXCEPTIONS`.

## Control flow
- Initializes floating-point exception state, unpacks the quad input, converts it to a signed `TItype`, handles any exceptions, and returns the integer result.

## Dependencies
- Active only under `_ARCH_PPC64`.
- Includes `soft-fp.h` and `quad-float128.h`.

## Integration points
- Supplies the software implementation selected directly or via ifunc for `__fixkfti`.

## Risks
- Exception behavior and rounding/truncation policy come from soft-fp macros and must match compiler expectations.

## Test/build signals
- Tests should cover large magnitudes, negative values, out-of-range inputs, NaNs, infinities, and truncation toward zero.

