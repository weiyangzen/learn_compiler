# Research: sources/bpf-next/fs/btrfs/block-group.h

Source group: `group-003530-9531e93efc50`
Grouped report: `Docs/researches/groups/group-003530-9531e93efc50_research.md`

## `sources/bpf-next/fs/btrfs/block-group.h`
- Purpose: shared block-group model and API. It defines the in-memory `struct btrfs_block_group`, caching control, discard/chunk-allocation enums, runtime flags, and helper predicates used across allocator, discard, transaction, and zoned code.
- Important symbols: `enum btrfs_chunk_alloc_enum` controls when new chunks may be allocated; `enum btrfs_block_group_flags` tracks runtime-only state such as removed/new/fully-remapped/zone-active; `enum btrfs_caching_type` and `struct btrfs_caching_control` describe async cache fill state; `enum btrfs_block_group_size_class` supports data-only size-class allocation.
- Key fields in `struct btrfs_block_group`: live accounting (`used`, `reserved`, `pinned`, `delalloc_bytes`, `bytes_super`, `remap_bytes`), persistence tracking (`last_used`, `last_flags`, `cache_generation`, `disk_cache_state`), concurrency/list membership (`cache_node`, `list`, `bg_list`, `ro_list`, `dirty_list`, `io_list`, `discard_list`, `active_bg_list`, `refs`, `frozen`), zoned state (`alloc_offset`, `zone_unusable`, `zone_capacity`, `meta_write_pointer`, `physical_map`), and size-class / reclaim fields.
- Dependencies: Linux atomics, locks, lists, RB tree, waitqueues, and `free-space-cache.h`; public Btrfs tree flags from `uapi/linux/btrfs_tree.h`.
- Integration role: this header is the contract that lets other subsystems treat block groups as allocatable, cacheable, discardable, reclaimable, and transaction-tracked objects without duplicating state definitions.
- Main risks: comments encode lock ownership and list multiplexing rules; `bg_list` is reused for several unrelated lists; `btrfs_block_group_done()` depends on a memory barrier; `btrfs_block_group_available_space()` and `btrfs_is_block_group_used()` require the bg lock; size-class logic only applies to non-zoned data-only groups.
- Study notes: the field comments are unusually valuable here. They explain which counters are semantic state versus transaction/cache/discard plumbing, and which lock protects each class of fields.
