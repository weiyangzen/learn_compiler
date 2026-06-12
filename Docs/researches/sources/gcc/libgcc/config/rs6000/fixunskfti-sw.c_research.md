# Research: sources/gcc/libgcc/config/rs6000/fixunskfti-sw.c

## Purpose
Implements software conversion from IEEE quad to unsigned 128-bit integer on PPC64.

## Important APIs/data structures
- Exports `__fixunskfti_sw`.
- Uses the same soft-fp quad unpack/convert exception macros as the signed variant.

## Control flow
- Unpacks the input, converts it to unsigned `UTItype` with `FP_TO_INT_Q(..., 0)`, handles exceptions, and returns.

## Dependencies
- Requires `_ARCH_PPC64`.
- Includes `soft-fp.h` and `quad-float128.h`.

## Integration points
- Software counterpart for `__fixunskfti`, optionally selected by ifunc dispatch.

## Risks
- Out-of-range and negative-input behavior is determined by soft-fp conventions and must stay aligned with compiler lowering assumptions.

## Test/build signals
- Coverage should include negative inputs, values just below and above `2^128`, and NaN/infinity cases.

