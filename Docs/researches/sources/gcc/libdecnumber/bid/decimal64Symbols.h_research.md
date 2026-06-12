# Research: sources/gcc/libdecnumber/bid/decimal64Symbols.h

## Purpose
This header forwards decimal64 symbol declarations or symbol-renaming macros from the shared DPD implementation into the BID directory.

## Important APIs/Data Structures
Its only content is `#include "dpd/decimal64Symbols.h"`. There are no local APIs or data structures beyond that delegation.

## Control Flow
No runtime or conditional logic is present. The file performs one include and nothing more.

## Dependencies
The file depends directly on `dpd/decimal64Symbols.h`. `Makefile.in` lists the local stub as a dependency of the selected `decimal64.o` build.

## Integration Points
This stub participates in the wrapper pattern where the BID-side translation unit remaps symbol names before including the shared implementation. It keeps the include path stable even though the actual symbol definitions are shared.

## Risks
The indirection obscures where symbol policy is really defined and leaves no room for BID-specific symbol handling. Problems would likely appear only when wrapper sources are compiled, not by inspecting this file alone.

## Test/Build Signals
Its only observable signal is build dependency participation. Compilation failures would surface through symbol-related errors in the decimal64 wrapper build.
