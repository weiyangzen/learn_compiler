# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/hardware_physmem.c

## Purpose
Publishes total physical memory through the liblzma API while hiding tuklib symbol-visibility details.

## Important APIs/Data Structures
- `lzma_physmem()`: public wrapper returning `tuklib_physmem()`.

## Control Flow
There is a single execution path: call the tuklib helper and return the result.

## Dependencies
Depends on `common.h` and `tuklib_physmem.h`.

## Integration Points
This helper supports memory-limit heuristics elsewhere in liblzma or in applications that want to size compression/decompression settings based on available RAM.

## Risks
All platform-specific detection risk sits in tuklib. This wrapper exists mainly to control public ABI and visibility, so the main maintenance risk is accidentally bypassing that layering.

## Test/Build Signals
The file is essentially an ABI shim; successful linkage and correct tuklib integration are the main signals.
