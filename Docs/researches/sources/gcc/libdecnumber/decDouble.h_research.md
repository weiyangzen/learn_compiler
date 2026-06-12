# Research: sources/gcc/libdecnumber/decDouble.h

## Purpose
`decDouble.h` defines the public interface for the 64-bit IEEE-style decimal floating-point format used by libdecnumber. It establishes the binary layout container, format constants, conversion APIs, arithmetic APIs, and classification helpers for decimal64 values.

## Important APIs/Data Structures
The main data structure is `decDouble`, a union exposing the same 8-byte payload as `bytes`, `shorts`, `words`, and optionally `longs` when `DECUSE64` is enabled. The header also defines format constants such as `DECDOUBLE_Pmax`, `DECDOUBLE_Emin`, `DECDOUBLE_Emax`, `DECDOUBLE_Bias`, `DECDOUBLE_Declets`, and `DECDOUBLE_String`.

The API surface is broad:

- Construction and conversion: `decDoubleFromBCD`, `decDoubleFromInt32`, `decDoubleFromPacked`, `decDoubleFromPackedChecked`, `decDoubleFromString`, `decDoubleFromUInt32`, `decDoubleFromWider`, `decDoubleToBCD`, `decDoubleToPacked`, `decDoubleToString`, `decDoubleToEngString`, `decDoubleToInt32`, `decDoubleToUInt32`, exact integer variants, `decDoubleToWider`, and `decDoubleZero`.
- Arithmetic and transforms: `decDoubleAdd`, `decDoubleSubtract`, `decDoubleMultiply`, `decDoubleDivide`, `decDoubleFMA`, `decDoubleQuantize`, `decDoubleReduce`, `decDoubleScaleB`, `decDoubleRotate`, `decDoubleShift`, and neighboring-value operations.
- Comparisons and copies: `decDoubleCompare*`, `decDoubleCanonical`, `decDoubleCopy*`.
- Classification and inspection: `decDoubleClass`, `decDoubleClassString`, `decDoubleDigits`, `decDoubleGetCoefficient`, `decDoubleGetExponent`, `decDoubleIs*`, `decDoubleRadix`, `decDoubleSameQuantum`, and `decDoubleVersion`.

It also defines macro adapters `decDoubleToNumber` and `decDoubleFromNumber` so callers can bridge to `decimal64`/`decNumber` conversion routines without forcing those dependencies into the ABI surface directly.

## Control Flow
As a header, the control flow is declarative. The notable compile-time flow is:

- The include guard prevents duplicate type and prototype emission.
- `decContext.h` and `decQuad.h` are pulled in because many operations require a context or the next wider format.
- `decDoubleSymbols.h` is included before the declarations so libgcc symbol remapping affects the entire API surface.
- The optional `longs` union member appears only when `DECUSE64` is enabled.
- `decDoubleToNumber` and `decDoubleFromNumber` are implemented as macros rather than functions to avoid forcing extra dependencies.

At runtime, callers are expected to pass `decContext` into operations that need rounding, exponent handling, or exception reporting.

## Dependencies
Direct dependencies are `decContext.h`, `decQuad.h`, and `decDoubleSymbols.h`. The macro conversion bridges depend on `decimal64ToNumber` and `decimal64FromNumber` existing in the wider decimal stack. The classification enums used by `decDoubleClass` come from `decContext.h`.

## Integration Points
This header is the front door for decimal64 consumers inside GCC’s decimal runtime and any code sharing libdecnumber’s fixed-width decimal APIs. It integrates upward with generic decimal-number conversion code and sideways with `decQuad` for widening operations. The symbol shim allows the same surface to participate in libgcc without renaming all declarations manually.

## Risks
The union layout assumes exact 8-byte storage and shared aliasing across different integer widths, so platform assumptions matter. The macro-based `decDoubleToNumber` and `decDoubleFromNumber` conversions can hide dependency edges from readers and tools. Because most operations are declared here but implemented through shared-code instantiation elsewhere, API drift is possible if declarations and macro-specialized implementations stop matching.

## Test/Build Signals
The detailed format constants provide strong build-time expectations for precision, exponent limits, and string buffer sizing. The presence of checked and exact conversion variants indicates that callers are expected to verify error paths, not just happy-path arithmetic. There are no direct tests in this file, but a comprehensive build should exercise arithmetic, string conversion, packed/BCD conversion, widening, and classification through the declared API.
