# Research: sources/bpf-next/fs/verity/open.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/open.c`
Purpose: initializes and caches per-inode fs-verity metadata, validates descriptors, computes Merkle topology, and hooks verity enforcement into file open.

- Important symbols: global `fsverity_info_hash` plus `fsverity_info_cachep`; `fsverity_init_merkle_tree_params()` validates block size/hash/salt and computes `level_start[]`, `tree_size`, and `tree_pages`; `fsverity_create_info()` converts an on-disk descriptor into cached state and optional verification bitmap; `fsverity_get_descriptor()` loads/validates filesystem-provided descriptors; `__fsverity_file_open()` rejects writable opens and ensures metadata is cached.
- Dependencies: rhashtable, kmem cache, filesystem verity ops `get_verity_descriptor`, public inode flag `S_VERITY`, and optional signature verification.
- Integration role: this is the metadata loader/cacher that every verified read depends on. It also provides the stable cached `file_digest` and `root_hash`.
- Risks: caching is keyed by inode pointer and races are resolved by hash-table insert-or-find logic; descriptor validation must be strict because later code trusts sizes and root hash contents. Large sub-page-tree files allocate a bitmap sized by tree pages.
- Study notes: read this before `verify.c`; it explains how block/page relationships and tree indexing are derived.
