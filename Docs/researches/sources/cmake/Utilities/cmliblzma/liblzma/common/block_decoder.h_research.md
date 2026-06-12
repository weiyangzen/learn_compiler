# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/block_decoder.h

## Purpose
Declares the internal initializer for the `.xz` Block streaming decoder.

## Important APIs/Data Structures
- Declares `lzma_block_decoder_init(lzma_next_coder *next, const lzma_allocator *allocator, lzma_block *block)`.

## Control Flow
No runtime logic exists in the header. It is an interface layer between higher-level wrappers and the actual decoder implementation.

## Dependencies
Depends on `common.h` for shared liblzma types.

## Integration Points
Included by `block_decoder.c` and by wrappers such as `block_buffer_decoder.c`.

## Risks
Low direct risk; the key concern is interface stability with all internal callers.

## Test/Build Signals
Its internal-only naming and lack of public export decoration mark it as private decoder plumbing.
