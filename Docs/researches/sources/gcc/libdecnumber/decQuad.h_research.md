# Research: sources/gcc/libdecnumber/decQuad.h

## Purpose
This header defines the public 128-bit decimal floating-point type `decQuad`, its format constants, and the full API surface for conversions, arithmetic, comparisons, and classification.

## Important APIs/Data Structures
`decQuad` is a union exposing the same 16-byte payload as bytes, shorts, words, and optionally 64-bit longs. Key constants include `DECQUAD_Pmax`, `DECQUAD_Emin`, `DECQUAD_Emax`, `DECQUAD_Bias`, `DECQUAD_Declets`, and the shared special encodings `DECFLOAT_Sign`, `DECFLOAT_NaN`, `DECFLOAT_sNaN`, and `DECFLOAT_Inf`. The API is broad: constructors from strings, integers, BCD, packed decimal, and wider formats; arithmetic like `decQuadAdd`, `decQuadMultiply`, `decQuadFMA`; comparisons; classification helpers; and integer/packed/BCD/string extraction.

## Control Flow
The header is declarative, but it also defines the important integration macros `decQuadToNumber` and `decQuadFromNumber`, which forward to `decimal128ToNumber` and `decimal128FromNumber`. That means storage conversion goes through the DPD module while arithmetic and utility operations are generated elsewhere.

## Dependencies
It requires `decContext.h`, includes `decQuadSymbols.h`, and assumes `DECUSE64` may have been set before inclusion. It also depends conceptually on `decimal128` for `decNumber` bridging through macros.

## Integration Points
`decQuad.c` binds the generic decimal-float shared code to this interface. `decSingle.h` includes this header because some shared constants are reused across widths. The `decimal128` DPD layer is the persistence/interchange backend for `decQuad` to/from `decNumber`.

## Risks
The union-based raw storage exposure is useful but makes callers sensitive to endianness and bit layout assumptions. The API is also split across template-generated code and macro forwards, so readers need both this header and the DPD backend to understand full behavior.

## Test/Build Signals
The header publishes exact format bounds and string buffer expectations, which are natural targets for conformance testing. Its dependence on `decQuadSymbols.h` means build output changes under `IN_LIBGCC2`.
