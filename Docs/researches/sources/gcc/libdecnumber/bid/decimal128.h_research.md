# Research: sources/gcc/libdecnumber/bid/decimal128.h

## Purpose
This header is a forwarding stub that reuses the DPD `decimal128` declarations for the BID directory layout. It avoids maintaining a separate declaration surface for BID-specific wrappers.

## Important APIs/Data Structures
The entire file is a single `#include "dpd/decimal128.h"`. That means its effective API surface is whatever `dpd/decimal128.h` declares for the `decimal128` type and related functions, but this listed file itself contributes no new declarations or macros.

## Control Flow
There is no executable logic. Preprocessor flow is only a single include forwarding request into the DPD header.

## Dependencies
Its sole explicit dependency is `dpd/decimal128.h`. In build terms, `Makefile.in` lists this file as a prerequisite for compiling the selected `decimal128.c` implementation.

## Integration Points
The header is used by `host-ieee128.c` and by the `decimal128.c` wrapper path in this BID directory. It lets BID-side sources include a local `decimal128.h` while still sharing the canonical declaration source with the DPD implementation.

## Risks
Because this file is only an include shim, any mismatch between BID wrapper behavior and the reused DPD declarations would not be caught here. The design also hides where the real declarations live, so tooling or developers that inspect only this directory can miss the true API source.

## Test/Build Signals
Its main signal is dependency participation: changing the include target would force recompilation of the BID decimal128 wrapper and host bridge. Since the file is only one line, failures are likely to appear as missing declarations or incompatible types during compilation rather than at runtime.
