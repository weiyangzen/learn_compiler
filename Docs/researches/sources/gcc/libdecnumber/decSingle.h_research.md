# Research: sources/gcc/libdecnumber/decSingle.h

## Purpose
This header defines the public `decSingle` 32-bit decimal floating-point type and its non-arithmetic API.

## Important APIs/Data Structures
`decSingle` is a union exposing the 4-byte payload as bytes, shorts, and words. Key constants include `DECSINGLE_Pmax`, `DECSINGLE_Emin`, `DECSINGLE_Emax`, `DECSINGLE_Bias`, and `DECSINGLE_Declets`. The API covers construction from strings, packed/BCD data, and wider decimals; coefficient and exponent extraction/set; formatting to strings or packed/BCD; widening to `decDouble`; and simple metadata calls like `decSingleRadix` and `decSingleVersion`. `decSingleToNumber` and `decSingleFromNumber` are macro forwards to `decimal32`.

## Control Flow
The header is declarative but its macros establish a layered design: storage conversion to/from `decNumber` is delegated to `decimal32`, while other utilities are provided by the `decSingle.c` shared-code instantiation.

## Dependencies
It includes `decContext.h`, `decQuad.h`, and `decDouble.h`, then `decSingleSymbols.h`. Depending on `decQuad.h` also imports shared decimal-float constants used across widths.

## Integration Points
This type sits above the DPD `decimal32` representation and below `decDouble` widening operations. It gives callers a compact fixed-width decimal API without exposing the arbitrary-precision `decNumber` surface directly.

## Risks
The header advertises only non-arithmetic operations, which is easy to overlook because `decQuad` exposes much more. The macro-based `decSingleFromNumber`/`ToNumber` indirection also means storage semantics come from another module rather than this header’s own declarations.

## Test/Build Signals
Its format constants and explicit function list clearly show intended use. The absence of arithmetic declarations is itself an important interface signal that tests and callers must respect.
