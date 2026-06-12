# Research: sources/gcc/libdecnumber/dpd/decimal32.c

## Purpose
This file implements DPD decimal32 conversion to and from `decNumber`, direct string formatting, canonicalization checks, and debug display support.

## Important APIs/Data Structures
Core APIs are `decimal32FromNumber`, `decimal32ToNumber`, `decimal32ToString`, `decimal32ToEngString`, `decimal32IsCanonical`, and `decimal32Canonical`. The implementation uses a 32-bit `uInt` working word, combination-field lookup tables `COMBEXP` and `COMBMSD`, DPD tables, and shared helpers `decDigitsToDPD` and `decDigitsFromDPD`.

## Control Flow
`decimal32FromNumber` optionally re-rounds via `decNumberPlus` under a decimal32 context, then handles specials, zeros with exponent clamping, or finite encodings before storing the final 32-bit word. `decimal32ToNumber` reverses that path by loading the word, decoding sign and combination fields, reconstructing the unbiased exponent, and decoding one to three declets depending on payload shape. `decimal32ToString` contains an optimized formatting path that decodes declets directly into character groups and decides between plain and exponential notation based on the adjusted exponent.

## Dependencies
It includes `dconfig.h`, `decNumber.h`, `decNumberLocal.h`, and `decimal32.h`, plus standard string and stdio headers. It declares shared table/function dependencies implemented elsewhere, especially in `decimal64.c`.

## Integration Points
`decSingle.h` forwards `decSingleToNumber` and `decSingleFromNumber` to this module, so decimal32 is the storage backend for the higher-level `decSingle` wrapper.

## Risks
The fast path for `DECDPUN==3` bypasses the generic encoder and therefore needs to stay in sync with the general DPD layout. The string builder is intentionally optimized around fixed-size `memcpy`, which improves performance but makes buffer-position logic dense.

## Test/Build Signals
The file propagates clamping and other status through `decContextSetStatus`, has `DECTRACE`/`DECCHECK` debug hooks, and exposes canonicality checks. Useful tests include exact-boundary precision, subnormal and clamped zero cases, and string-format transitions between plain and exponential output.
