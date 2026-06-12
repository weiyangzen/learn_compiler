# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/index_hash.c

## Purpose
Validates an on-disk Index against block-size information collected while decoding Blocks, using O(1) memory instead of building a full `lzma_index`.

## Important APIs/Data Structures
- `lzma_index_hash_info`: accumulates block totals, record count, encoded list size, and a hash/check state.
- `struct lzma_index_hash_s`: state machine tracking block-side info, record-side info, current decode fields, VLI position, and CRC32.
- Public APIs: `lzma_index_hash_init/end`, `lzma_index_hash_size`, `lzma_index_hash_append`, `lzma_index_hash_decode`.

## Control Flow
During Block decoding, callers feed observed `(unpadded_size, uncompressed_size)` pairs into `lzma_index_hash_append()`, which validates cumulative limits and updates a check hash. Later, `lzma_index_hash_decode()` parses the serialized Index field, recomputes equivalent totals and a second hash, checks that counts and cumulative sizes never exceed the observed block totals, verifies padding and CRC32, and finally compares the two hashes for exact structural agreement.

## Dependencies
Depends on `common.h`, `index.h`, `check.h`, VLI helpers, and CRC/check routines.

## Integration Points
This file is central to `stream_decoder.c` and `stream_decoder_mt.c`, which use it instead of materializing a full Index during forward decompression.

## Risks
The approach trades memory for stronger reliance on cumulative arithmetic and hash correctness; a bug in `hash_append()` or the size formulas would invalidate all stream-footer verification. The state machine is intentionally similar to the full Index encoder/decoder, so maintenance drift between them is a real risk.

## Test/Build Signals
The code explicitly references its similarity to `index_encode()` and `index_decode()`, which is a maintenance cue. Fuzzing builds can suppress immediate CRC mismatch aborts, matching the pattern used in the full decoder.
