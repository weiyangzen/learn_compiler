# Research: sources/bpf-next/fs/minix/itree_common.c

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/minix/itree_common.c`
- Purpose: generic indirect-block tree implementation shared by Minix V1 and V2 block mapping/truncation code through textual inclusion.
- Important symbols:
  - `Indirect` captures a chain element: pointer slot, cached key, and backing `buffer_head`.
  - `get_branch()` walks the direct/indirect tree, validating the chain under `pointers_lock`; returns either success (`NULL`) or the first missing/failed element.
  - `alloc_branch()` allocates missing indirect/data blocks and initializes parent indirect blocks.
  - `splice_branch()` links a newly allocated branch into the inode atomically under `pointers_lock`.
  - `get_block()` is the main mapper for logical block -> physical block, including create-on-write allocation and retry on concurrent truncate (`-EAGAIN`).
  - `truncate()` and `free_branches()` recursively free data/indirect blocks beyond EOF.
- Dependencies/integration:
  - Expects version-specific definitions from includers: `DEPTH`, `DIRECT`, `block_t`, `block_to_cpu()`, `cpu_to_block()`, `i_data()`, `block_to_path()`.
  - Calls Minix allocation/free helpers and metadata-buffer tracking (`mmb_mark_buffer_dirty`).
  - Feeds filesystem `get_block` and truncate implementations used by `inode.c` address-space ops.
- Risks/edge cases:
  - Concurrency is guarded by a file-local static `pointers_lock`; because this file is included into both V1 and V2 translation units, each gets its own lock instance.
  - Allocation rollback is manual; partial failure frees previously allocated blocks and forgets intermediate buffers.
  - Truncation depends on chain revalidation and retries when truncate races with mapping.
- Study notes:
  - `find_shared()` isolates the highest shared indirect pointer when truncating partial trees.
  - `nblocks()` computes total sectors including indirect blocks, which feeds `stat->blocks` accounting in `inode.c`.
