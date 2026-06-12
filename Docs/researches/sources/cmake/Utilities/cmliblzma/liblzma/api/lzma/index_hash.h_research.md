# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/index_hash.h

## Purpose
This header declares a constant-memory Index validation mechanism. Instead of materializing a full `lzma_index`, it hashes appended Block records and then validates that the serialized Index field matches those accumulated records.

## Important APIs/data structures
The core type is opaque `lzma_index_hash`. The API is small: `lzma_index_hash_init`, `lzma_index_hash_end`, `lzma_index_hash_append`, `lzma_index_hash_decode`, and `lzma_index_hash_size`.

## Control flow
The intended sequence is explicit. First initialize the hash state, then call `lzma_index_hash_append` once per Block using its `unpadded_size` and `uncompressed_size`. After appends are complete, feed the serialized Index bytes incrementally to `lzma_index_hash_decode` until it returns `LZMA_STREAM_END`. Once decode begins, no more appends are allowed.

## Dependencies
This file depends on `lzma_vli`, `lzma_ret`, and allocator types from the core API. Its reliability goal is tied to the best available checksum implementation chosen internally.

## Integration points
It complements `index.h`: both work with the same logical Block record data, but this API is optimized for validation without full Index storage. It is also relevant to Stream Footer verification because `lzma_index_hash_size` helps validate Backward Size.

## Risks
The state machine is strict. Mixing append and decode phases incorrectly becomes `LZMA_PROG_ERROR`, and any mismatch between earlier appended Block metadata and the decoded Index yields `LZMA_DATA_ERROR`. Applications also need to manage partial-input `LZMA_OK` and `LZMA_BUF_ERROR` returns correctly.

## Test/build signals
Tests should cover incremental decode boundaries, exact match versus mismatch cases, and size reporting for footer validation. This API is small but stateful, so ordering errors are a primary regression target.
