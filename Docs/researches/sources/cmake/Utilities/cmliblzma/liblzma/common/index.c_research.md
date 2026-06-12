# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/index.c

## Purpose
Implements liblzma’s in-memory representation of `.xz` Indexes, including append, concatenate, duplicate, size accounting, and iterator/location APIs over concatenated Streams and Blocks.

## Important APIs/Data Structures
- Internal tree structures: `index_tree_node`, `index_tree`, `index_group`, `index_stream`, and `struct lzma_index_s`.
- Public APIs include `lzma_index_init/end`, `lzma_index_memusage/memused`, `lzma_index_append`, `lzma_index_cat`, `lzma_index_dup`, `lzma_index_stream_flags`, `lzma_index_stream_padding`, `lzma_index_iter_*`, and size/query helpers.
- `index_tree_append()`, `index_tree_next()`, and `index_tree_locate()` implement the ordered tree backbone.

## Control Flow
The file maintains Streams in one AVL-like append-only tree and per-stream record groups in another tree optimized for sequential growth. `lzma_index_append()` validates VLI and size limits, grows or allocates a record group, stores cumulative compressed/uncompressed sums, and updates global totals. `lzma_index_cat()` rebases all streams from a source index onto a destination index and then transfers ownership of the source tree. Iterator APIs walk or locate records by traversing those trees and derive stream/block offsets lazily in `iter_set_info()`.

## Dependencies
Depends on `common.h`, `index.h`, and `stream_flags_common.h` for size arithmetic, allocation, and Stream Flag validation.

## Integration Points
This file is the core data model used by Index encoder/decoder, reverse file-info decoding, stream decoders, and any public API that reports block locations or stream totals.

## Risks
The tree code assumes sequential append semantics to simplify balancing; reusing it for arbitrary insertions would be incorrect. Multiple public size limits are enforced in different places (`LZMA_VLI_MAX`, `UNPADDED_SIZE_MAX`, `LZMA_BACKWARD_SIZE_MAX`), so regression risk is highest around overflow handling. Iterator internals intentionally avoid storing a pointer to the last group because `lzma_index_cat()` may reallocate it; that contract is subtle but important.

## Test/Build Signals
The file is dense with assertions around tree shape, offset monotonicity, and iterator invariants. The split between public APIs and internal helpers suggests broad unit and integration coverage pressure even though tests are not in this subset.
