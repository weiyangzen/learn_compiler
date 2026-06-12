# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_buffer_encoder.h

## Purpose
Declares internal support for 64-bit Block output-size estimation used by the one-shot Block encoder and multithreaded stream encoder code.

## Important APIs/Data Structures
- Declares `uint64_t lzma_block_buffer_bound64(uint64_t uncompressed_size)`.

## Control Flow
No runtime logic is present. The header exists to expose a non-ABI-breaking internal helper while the public `size_t` API remains unchanged.

## Dependencies
Depends on `common.h` for integer and liblzma type definitions.

## Integration Points
Referenced by `block_buffer_encoder.c` and by other internal code such as `stream_encoder_mt.c`, per the comment.

## Risks
Low direct risk; the main concern is keeping the declaration synchronized with the implementation and preserving the intended separation between internal 64-bit logic and public ABI.

## Test/Build Signals
The file comment explicitly states this was introduced because the original public API is `size_t`-based and cannot be widened without ABI breakage.
