# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_decoder.h

## Purpose
Declares the internal initializer for the single-threaded `.xz` Stream decoder.

## Important APIs/Data Structures
- `lzma_stream_decoder_init(lzma_next_coder *next, const lzma_allocator *allocator, uint64_t memlimit, uint32_t flags)`.

## Control Flow
The header provides no runtime logic; it simply exposes the initialization hook for other internal wrappers and entry points.

## Dependencies
Includes `common.h`.

## Integration Points
Used by `stream_buffer_decoder.c` and forms the baseline decoder interface mirrored by the multithreaded variant.

## Risks
Because the decoder behavior is heavily flag-driven, keeping this declaration aligned with the implementation is important for all wrappers that forward flags and memlimits.

## Test/Build Signals
Compile/link success of internal users is the main signal for this file.
