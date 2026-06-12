# Research: sources/gcc/libdecnumber/decQuadSymbols.h

## Purpose
This header remaps the extensive `decQuad` API to libgcc-private symbol names when required.

## Important APIs/Data Structures
There are no data structures. The substantive content is the broad rename table covering constructors, arithmetic, comparisons, classification, packed/BCD helpers, integer conversions, and version/query functions. The table is notably much larger than the `decSingle` or packed-decimal symbol sets because `decQuad` exposes the full arithmetic surface.

## Control Flow
The logic is strictly conditional preprocessing under `IN_LIBGCC2`. The file either leaves public names untouched or rewrites every `decQuad*` identifier to a `__decQuad*` variant.

## Dependencies
It depends on being included before function declarations are consumed, typically through `decQuad.h`. The only explicit control input is `IN_LIBGCC2`.

## Integration Points
This header is part of the namespace-isolation layer that lets GCC/libgcc embed decimal floating-point support without colliding with separately linked `libdecnumber` copies or related decimal support libraries.

## Risks
A rename table this large is maintenance-sensitive. New `decQuad` APIs must be mirrored here or builds can produce partial namespace rewriting. Because the mechanism is macro-based, errors usually surface at link time.

## Test/Build Signals
The presence of all declared `decQuad` entry points in the remap table is itself a build-integrity signal. Successful libgcc builds and symbol inspection are the main validation mechanisms.
