# Research: sources/bpf-next/fs/btrfs/lru_cache.c

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/lru_cache.c`
- Purpose: generic small LRU cache built from a maple tree plus per-key linked lists to handle key collisions or multi-generation entries.
- Important symbols: `btrfs_lru_cache_init`, `btrfs_lru_cache_lookup`, `btrfs_lru_cache_store`, `btrfs_lru_cache_remove`, `btrfs_lru_cache_clear`, and local helper `match_entry`.
- Dependencies: uses `maple_tree`, `list_head`, `kfree`, and `ASSERT` from `messages.h`.
- Integration role: reusable Btrfs utility for caches keyed by `u64`, with optional `gen` disambiguation. The implementation supports 32-bit maple-tree key-width limitations by storing collisions in linked lists.
- Risks: ownership is strict: entries must be kmalloc-allocated and embedded at offset 0 as documented in the header, because removal frees the entry directly. No locking is provided, so callers must serialize access. Eviction occurs before incrementing `size`, which is subtle but intentional.
- Study notes: good example of a kernel container utility that handles 32-bit vs 64-bit key-width issues without changing caller-visible key type.
