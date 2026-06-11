# Research: sources/bpf-next/drivers/md/dm-pcache/cache_dev.h

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache_dev.h`
- Purpose: constants and structures for pcache cache-device layout and superblock.
- Important symbols/config: persistent layout offsets/sizes (`PCACHE_SB_OFF`, `PCACHE_CACHE_INFO_OFF`, `PCACHE_CACHE_CTRL_OFF`, `PCACHE_SEGMENTS_OFF`), device minima, segment size, accessor macros like `CACHE_DEV_SB()` and `CACHE_DEV_SEGMENT()`, `struct pcache_sb`, `struct pcache_cache_dev`.
- Dependencies/integration: shared by cache-device init and the broader cache layer; exposes the on-media address map used throughout the subsystem.
- Risks/study notes: this header effectively documents the pcache disk format root. Any layout change here is ABI-breaking for existing formatted cache devices.
