# Research: sources/gcc/libdecnumber/dpd/decimal128.c

## Purpose
This file implements IEEE-style DPD decimal128 conversion to and from `decNumber`, string rendering, canonicalization checks, and debug display helpers.

## Important APIs/Data Structures
Major entry points are `decimal128FromNumber`, `decimal128ToNumber`, `decimal128ToString`, `decimal128ToEngString`, `decimal128IsCanonical`, and `decimal128Canonical`. The implementation uses 128-bit payloads as four `uInt` words, `COMBEXP`/`COMBMSD` tables for combination-field decoding, and shared DPD helpers `decDigitsToDPD` and `decDigitsFromDPD`.

## Control Flow
`decimal128FromNumber` first checks whether precision or exponent force pre-rounding under a decimal128 context, then handles specials, zero-clamping, or finite coefficient encoding before writing the word array back to bytes with endianness handling. `decimal128ToNumber` loads words from bytes, decodes sign/combination/exponent, determines whether the payload is special or finite, and reconstructs the coefficient by selecting how many declets to decode. String conversion can either round-trip through `decNumberToEngString` or build the scientific string directly from decoded declets and exponent metadata. Canonicality checks inspect the encoded declets and combination field without converting through `decNumber`.

## Dependencies
It includes `dconfig.h`, `decNumber.h`, `decNumberLocal.h`, and `decimal128.h`, plus `<string.h>` and `<stdio.h>`. It depends on shared tables and helpers declared extern, some of which are implemented in `decimal64.c`.

## Integration Points
This file is the backend for `decQuadFromNumber` and `decQuadToNumber` macros in `decQuad.h`. It is also the highest-precision DPD storage layer among the listed decimal32/64/128 modules.

## Risks
The encoding path is bit-sensitive and endianness-sensitive, especially around the split combination/exponent fields. Payload preservation for NaNs is partial by design and limited by coefficient-fit checks. The direct string builder is optimized but intricate, so off-by-one mistakes in digit placement or exponent formatting would be easy to introduce.

## Test/Build Signals
The file contains several built-in validation cues: clamping status propagation through `decContextSetStatus`, `DECTRACE`/`DECCHECK`-gated debug display, and explicit canonicality helpers. Good tests are boundary exponents, NaN payloads, zeros with clamped exponents, and cross-endian byte-layout round trips.
