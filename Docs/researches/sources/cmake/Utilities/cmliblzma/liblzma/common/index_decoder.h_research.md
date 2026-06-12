# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/index_decoder.h

## Purpose
Declares the internal initializer for the streaming Index decoder.

## Important APIs/Data Structures
- `lzma_index_decoder_init(lzma_next_coder *next, const lzma_allocator *allocator, lzma_index **i, uint64_t memlimit)`.

## Control Flow
No executable logic exists in the header; it just exposes the initialization contract used by internal callers such as `file_info.c`.

## Dependencies
Includes `common.h` and `index.h`, so it depends on the shared coder infrastructure and Index type definitions.

## Integration Points
Bridges the reusable Index decode state machine in `index_decoder.c` to other internal components that need nested Index decoding.

## Risks
The primary risk is interface drift between the declaration and implementation, especially because callers pass ownership via `lzma_index **`.

## Test/Build Signals
Compile-time inclusion and successful linkage are the main signals for this header.
