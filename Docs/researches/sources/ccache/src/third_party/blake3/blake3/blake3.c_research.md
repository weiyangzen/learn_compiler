# Research: sources/ccache/src/third_party/blake3/blake3/blake3.c
## Purpose
`blake3.c` is the core reference/portable implementation of the BLAKE3 hash algorithm bundled with ccache. It manages chunk processing, tree hashing, lazy chaining-value merges, keyed modes, and extendable-output finalization.

## Important APIs/Data Structures
Important internal structures are `blake3_chunk_state` and local `output_t`. Core helpers include `chunk_state_*` functions, `output_chaining_value`, `output_root_bytes`, `compress_chunks_parallel`, `compress_parents_parallel`, `blake3_compress_subtree_wide`, `compress_subtree_to_parent_node`, `hasher_merge_cv_stack`, `hasher_push_cv`, `blake3_hasher_update_base`, and `blake3_hasher_finalize_seek`.

## Control Flow
Input is accumulated in chunk state until full blocks can be compressed. Larger inputs are split into power-of-two subtrees so SIMD-capable backends can process multiple chunks or parents in parallel. The hasher maintains a stack of chaining values and uses “lazy merging” so potential root nodes are not prematurely compressed with non-root flags. Finalization either emits the root directly when no stack exists or rolls up the stack and current chunk into a root output, supporting arbitrary output offsets via `seek`.

## Dependencies
It depends on `blake3.h`, `blake3_impl.h`, assert/bool/string standard headers, and optional TBB hooks through conditional compilation.

## Integration Points
The public BLAKE3 API declared in `blake3.h` is fully implemented here, while optimized backends such as `blake3_avx2.c` provide lower-level `hash_many` acceleration selected through the build system.

## Risks
This file carries algorithmic complexity: subtree sizing, stack merge invariants, and root-flag correctness are all subtle. A major documented design choice is lazy merging, which differs from the reference implementation strategy but preserves correctness while enabling better SIMD/all-at-once processing.

## Test/Build Signals
Strong signals include official test vectors, keyed and derive-key modes, empty input handling, large multi-chunk inputs, and extendable-output behavior. Build behavior also changes when `BLAKE3_USE_TBB` is enabled.
