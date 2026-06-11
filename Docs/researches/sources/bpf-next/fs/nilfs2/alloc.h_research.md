# Research: sources/bpf-next/fs/nilfs2/alloc.h

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nilfs2/alloc.h`
Purpose: public allocator interface and small geometry/cache definitions for NILFS2 persistent-object allocation.

Important symbols/configuration: `nilfs_palloc_entries_per_group` defines the core bitmap geometry; `struct nilfs_palloc_req` is the transaction carrier for one allocation/free operation; `struct nilfs_bh_assoc` and `struct nilfs_palloc_cache` define the tiny block cache. Bit operations are aliased to ext2 little-endian helpers via macros like `nilfs_set_bit_atomic` and `nilfs_find_next_zero_bit`.

Dependencies/integration: used by allocator consumers such as bmap/DAT code. Requires buffer-head and inode types, reinforcing that allocator operations are block-oriented metadata manipulations.

Risks: the ext2 bitop aliases bake in little-endian bitmap expectations. `nilfs_palloc_req` contains live buffer-head pointers, so lifecycle discipline is mandatory across prepare/commit/abort paths.

Study notes: this header gives the abstraction level: the allocator is transactional and buffer-head centric, not a simple in-memory bitmap allocator.
