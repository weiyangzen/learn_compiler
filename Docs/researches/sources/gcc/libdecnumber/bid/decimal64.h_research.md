# Research: sources/gcc/libdecnumber/bid/decimal64.h

## Purpose
This file is a forwarding header that makes the shared DPD decimal64 declarations available from the BID directory.

## Important APIs/Data Structures
The only local content is `#include "dpd/decimal64.h"`. All effective APIs and data structures come from that included header, not from new declarations in this file.

## Control Flow
There is no executable logic. Preprocessor execution is only the include of the shared header.

## Dependencies
The single dependency is `dpd/decimal64.h`. The file is also named in `Makefile.in` as a prerequisite for the selected `decimal64` build and is included by `host-ieee64.c`.

## Integration Points
It preserves a local include path for code in the BID directory while centralizing declarations in the DPD implementation. That supports implementation switching without changing include statements in nearby sources.

## Risks
The stub hides the real declaration source and offers no BID-specific adaptation layer. If local code ever needs divergent declarations from the shared DPD API, this file would need to stop being a pure forwarder.

## Test/Build Signals
Any issue here will emerge at compile time through `decimal64.c` or `host-ieee64.c`. The file does not carry independent runtime behavior or tests.
