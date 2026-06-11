# Research: sources/bpf-next/drivers/md/persistent-data/dm-space-map.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map.h`
- Purpose: abstract vtable interface for persistent per-block reference-count maps.
- Important symbols/configuration: `struct dm_space_map`, threshold callback type, and inline wrappers `dm_sm_*`.
- Dependencies: uses `dm_block_t` from the block-manager layer.
- Integration role: common allocator/accounting API consumed by the transaction manager and implemented by disk and metadata space-map backends.
- Risks: semantics are stricter than a simple free-count map. `get_nr_free()` means “allocatable now without violating rollback safety”, not merely zero-refcount blocks.
- Study notes: `new_block()` both finds and increments a block. The root-copy APIs expose a small serialized summary blob to be stored in a higher-level superblock.
