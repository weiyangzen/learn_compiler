# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/alone_decoder.h

## Purpose
Declares the internal initializer for the LZMA_Alone decoder.

## Important APIs/Data Structures
- Declares `lzma_alone_decoder_init(lzma_next_coder *next, const lzma_allocator *allocator, uint64_t memlimit, bool picky)`.

## Control Flow
No runtime logic exists here. It is a narrow interface header bridging common decoder infrastructure and the `.lzma` decoder implementation.

## Dependencies
Depends on `common.h` for `lzma_next_coder`, allocator types, and `bool`.

## Integration Points
Included by `alone_decoder.c` and `auto_decoder.c`, enabling either direct `.lzma` decoder setup or autodetected fallback.

## Risks
Minimal standalone risk; correctness depends on signature stability matching the implementation and all callers.

## Test/Build Signals
The small surface area signals this is internal plumbing rather than public API. Include guards and absence of public export macros reinforce that role.
