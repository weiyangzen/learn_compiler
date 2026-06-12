# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/index_encoder.h

## Purpose
Declares the internal initializer for the Index encoder state machine.

## Important APIs/Data Structures
- `lzma_index_encoder_init(lzma_next_coder *next, const lzma_allocator *allocator, const lzma_index *i)`.

## Control Flow
The header provides no runtime behavior. It exists to let higher-level coders or wrappers instantiate Index encoding through the internal `lzma_next_coder` protocol.

## Dependencies
Includes `common.h`.

## Integration Points
Used by `index_encoder.c` wrappers and by higher-level stream construction code that needs an internal Index encoder.

## Risks
Like the companion decoder header, its main risk is signature drift, not runtime logic.

## Test/Build Signals
Compilation of internal callers is the relevant signal here.
