# Research: sources/gcc/libdecnumber/bid/decimal128Symbols.h

## Purpose
This header is a symbol-forwarding shim for decimal128 symbol declarations or renaming macros. It delegates the actual symbol definitions to the shared DPD header.

## Important APIs/Data Structures
The file consists only of `#include "dpd/decimal128Symbols.h"`. No direct APIs or data structures are declared locally; the effective symbol surface is imported wholesale from the DPD side.

## Control Flow
There is no executable control flow. The only preprocessor action is inclusion of the shared symbols header.

## Dependencies
The single explicit dependency is `dpd/decimal128Symbols.h`. `Makefile.in` lists this BID-side stub as a prerequisite of the selected `decimal128.c` build, so it anchors dependency tracking in the local directory even though the content lives elsewhere.

## Integration Points
This file integrates local BID includes with the common decimal128 symbol-definition mechanism. It is part of the glue that lets the build switch implementation directories without changing higher-level dependency names.

## Risks
The indirection can obscure where symbol aliases are actually maintained. If BID-specific wrappers ever require distinct symbol policy from the shared DPD implementation, this file currently provides no place to encode that distinction.

## Test/Build Signals
The strongest build signal is inclusion in the `decimal128.o` dependency chain. Any errors would surface as symbol redefinition, missing macro, or declaration issues during compilation of the wrapper translation unit.
