# Research: sources/bpf-next/drivers/md/dm-pcache/cache_dev.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache_dev.c`
- Purpose: initializes and validates the persistent-memory cache device, maps it into kernel virtual address space, and manages free segment IDs.
- Important symbols: DAX mapping path `cache_dev_dax_init()`, fallback `build_vmap()`, superblock helpers `sb_read()/sb_write()/sb_init()/sb_validate()`, and allocator `cache_dev_get_empty_segment_id()`.
- Behavior/integration: requires the cache device to be DAX-capable and at least `PCACHE_CACHE_DEV_SIZE_MIN`; first boot formats the superblock and zeroes cache-info/control regions; runtime keeps a segment bitmap protected by `seg_lock`.
- Risks/study notes: endianness is a persistent format constraint via `PCACHE_SB_F_BIGENDIAN`. The direct-access path assumes PFN validity; otherwise it falls back to building a `vmap()` of pages. This file is where pcache’s pmem assumptions are most explicit.
