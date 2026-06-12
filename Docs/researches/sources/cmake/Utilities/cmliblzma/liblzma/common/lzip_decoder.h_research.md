# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/lzip_decoder.h

## Purpose
Declares the internal initializer for the lzip decoder.

## Important APIs/Data Structures
- `lzma_lzip_decoder_init(lzma_next_coder *next, const lzma_allocator *allocator, uint64_t memlimit, uint32_t flags)`.

## Control Flow
The header has no runtime behavior; it simply exposes the initialization function used by the public wrapper and any internal callers.

## Dependencies
Includes `common.h`.

## Integration Points
Acts as the narrow interface between the lzip decoder implementation and the generic stream/coder infrastructure.

## Risks
The contract is simple but ABI-sensitive: callers rely on this exact initializer signature to install the coder.

## Test/Build Signals
Successful inclusion and linkage are the relevant signals.
