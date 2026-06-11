# Research: sources/bpf-next/fs/verity/fsverity_private.h

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/fsverity_private.h`
Purpose: internal header for fs-verity types, limits, prototypes, logging macros, and feature-conditional declarations.

- Important symbols: `FS_VERITY_MAX_LEVELS`; `struct fsverity_hash_alg`; `union fsverity_hash_ctx`; `struct merkle_tree_params`; `struct fsverity_info`; `FS_VERITY_MAX_SIGNATURE_SIZE`; helper declarations for hashing, info-cache management, descriptor loading, signatures, workqueue init, and BPF exposure.
- Dependencies: includes public `linux/fsverity.h`, `linux/rhashtable.h`, crypto context types, and generated tracepoints.
- Integration role: defines the common data model shared across all fs-verity compilation units, especially `merkle_tree_params` and cached `fsverity_info`.
- Risks: the implementation-wide level limit of 8 and signature-size cap are part of the subsystem contract; callers assume digest/block sizes are powers of two and that `hash_block_verified` semantics match `verify.c`.
- Study notes: `merkle_tree_params` is the key struct to track; almost every file either initializes it, consumes it, or exposes it via tracepoints.
