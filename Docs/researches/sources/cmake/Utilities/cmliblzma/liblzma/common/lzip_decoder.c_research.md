# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/lzip_decoder.c

## Purpose
Decodes `.lz` (lzip) members using the LZMA1 decoder plus lzip-specific header/footer parsing, CRC verification, and optional concatenated-member handling.

## Important APIs/Data Structures
- `lzma_lzip_coder`: state for header/footer parsing, CRC32, member sizes, memory limits, flags, decoded LZMA options, and nested `lzma_decoder`.
- Public/internal APIs: `lzma_lzip_decoder_init()`, `lzma_lzip_decoder()`, `lzip_decoder_memconfig()`, `lzip_decoder_get_check()`.

## Control Flow
The state machine reads the `"LZIP"` magic, version, and dictionary-size byte; converts the lzip dictionary encoding into `lzma_options_lzma`; computes decoder memory usage; initializes an LZMA1 decoder with fixed `lc/lp/pb`; streams payload bytes while updating CRC and size counters; then reads and validates the footer fields. If concatenation is enabled, successful member completion resets the state to expect another magic string; trailing non-lzip data after at least one member is treated as end-of-stream rather than format failure.

## Dependencies
Depends on `lzip_decoder.h`, `lzma_decoder.h`, `check.h`, CRC32 helpers, and generic filter-initialization infrastructure.

## Integration Points
This file is a format adapter around the standard LZMA1 decoder, exposing lzip support through the same `lzma_stream` protocol as `.xz` decoding.

## Risks
The special handling for trailing junk after concatenated members is user-friendly but intentionally lossy if the junk starts with 1-3 bytes matching the lzip magic prefix. Memory-limit enforcement happens after dictionary parsing but before decoder initialization, so callers must handle restart after `LZMA_MEMLIMIT_ERROR`.

## Test/Build Signals
The file advertises CRC32 as the fixed integrity check through `get_check()`. Version support is deliberately narrow: only version 0 and unextended version 1 are accepted.
