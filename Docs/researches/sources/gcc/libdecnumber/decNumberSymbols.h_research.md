# Research: sources/gcc/libdecnumber/decNumberSymbols.h

## Purpose
This header remaps the public `decNumber` API symbols to internal libgcc-prefixed names when `IN_LIBGCC2` is defined. Its role is namespace isolation rather than algorithmic behavior.

## Important APIs/Data Structures
There are no data structures. The important surface is the macro list that renames almost the entire `decNumber` API, including arithmetic (`decNumberAdd`, `decNumberDivide`, `decNumberPower`), conversions (`decNumberFromString`, `decNumberToString`), classification helpers (`decNumberClass`, `decNumberIsNormal`), and shared tables such as `LNnn` and `d2utable`.

## Control Flow
Control is purely preprocessor-driven. In normal library builds the header is inert; in libgcc builds it rewrites symbol references at compile time so the same sources emit `__decNumber*` entry points.

## Dependencies
The only dependency is the `IN_LIBGCC2` build define. The header is typically pulled in through `decNumber.h`.

## Integration Points
All modules that include `decNumber.h` inherit these renames, which keeps `libdecnumber` and libgcc decimal support from exporting colliding global symbols in the same executable.

## Risks
Coverage has to stay synchronized with the actual public API. Missing remaps would create mixed symbol namespaces, while stale remaps could hide removed or renamed functions behind dead macros.

## Test/Build Signals
The key build signal is the `#ifdef IN_LIBGCC2` block. There are no runtime checks; correctness is determined by link behavior and symbol visibility during libgcc builds.
