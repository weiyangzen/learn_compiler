# Research: sources/gcc/libdecnumber/bid/decimal32.h

## Purpose
This header is a minimal forwarding shim that exposes the shared DPD decimal32 declarations under the BID directory path.

## Important APIs/Data Structures
The file contributes a single preprocessor directive: `#include "dpd/decimal32.h"`. Its effective APIs and data structures are therefore inherited from the included header rather than defined locally.

## Control Flow
No runtime logic exists. Preprocessor flow is only the include handoff to the DPD header.

## Dependencies
The sole direct dependency is `dpd/decimal32.h`. `host-ieee32.c` includes this local file, and `Makefile.in` uses it as a dependency for compiling the selected `decimal32` implementation.

## Integration Points
The stub provides path stability for BID-side sources while allowing the real type and function declarations to remain centralized in the shared DPD header. It is part of the implementation-switch mechanism driven by `enable_decimal_float`.

## Risks
This indirection can hide the true declaration source from local readers and tools. It also means any needed BID-specific declaration differences cannot be expressed here unless the file stops being a pure include shim.

## Test/Build Signals
Its relevance is purely build-time. If the included DPD header changes incompatibly, the resulting errors will surface when compiling `decimal32.c` or `host-ieee32.c`.
