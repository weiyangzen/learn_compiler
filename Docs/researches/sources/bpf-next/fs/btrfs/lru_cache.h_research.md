# Research: sources/bpf-next/fs/btrfs/lru_cache.h

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/lru_cache.h`
- Purpose: type definitions and API for the generic Btrfs LRU cache helper.
- Important symbols: `struct btrfs_lru_cache_entry`, `struct btrfs_lru_cache`, iteration macro `btrfs_lru_cache_for_each_entry_safe`, helper `btrfs_lru_cache_lru_entry()`, and function prototypes.
- Dependencies: `maple_tree`, `list_head`, `types.h`.
- Integration role: documents the storage contract for cache users, especially that `key` is full `u64` while the maple tree may only index lower bits on 32-bit systems.
- Risks: header comment constraints are operationally important: first-member embedding and kmalloc allocation are assumed by `.c`. Violating them is memory-corruption territory.
- Study notes: the note about same-low-32-bit keys on 32-bit systems is the key design rationale for the secondary linked-list structure.
