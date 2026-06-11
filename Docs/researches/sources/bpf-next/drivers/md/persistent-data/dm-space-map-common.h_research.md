# Research: sources/bpf-next/drivers/md/persistent-data/dm-space-map-common.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-common.h`
- Purpose: private format/API definitions for the low-level space-map engine.
- Important symbols/configuration: `struct disk_index_entry`, `struct disk_metadata_index`, `struct ll_disk`, `struct disk_sm_root`, bitmap header format, cache sizing (`IE_CACHE_SIZE`), and ll API prototypes.
- Dependencies: built on `dm-btree.h`.
- Integration role: defines the on-disk ABI used by `dm-space-map-common.c` and the root blob copied into higher-level superblocks.
- Risks: structure packing/alignment is persistent-format sensitive. `MAX_METADATA_BITMAPS` hard-limits the inline metadata index backend.
- Study notes: the comment succinctly describes the format split: bitmap tree for 0/1/2/many state, overflow refcount tree for exact “many”.
