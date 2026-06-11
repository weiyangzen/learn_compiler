# Research: sources/bpf-next/drivers/md/dm-pcache/segment.h

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/segment.h`
- Purpose: defines the segment metadata layout, flags, position helpers, init options, and data-copy function prototypes.
- Important symbols: `struct pcache_segment_info` is the on-media per-segment record; `PCACHE_SEG_INFO_FLAGS_HAS_NEXT` and `PCACHE_SEG_INFO_FLAGS_TYPE_MASK` encode linkage and type; `segment_info_set_type/get_type()` use bitfield helpers; `struct pcache_segment` describes one segment’s mapped data region.
- Dependencies: `pcache_internal.h` for metadata header and shared constants, Linux bio and bitfield support.
- Integration role: shared contract between generic segment code and specialized cache-segment logic. It defines the minimal on-media schema visible in this subset.
- Risks: type is packed into `flags`, so flag manipulation outside helpers could corrupt it. `segment_pos_advance()` hard-asserts with `BUG_ON`, making caller mistakes fatal.
- Study notes: only `PCACHE_SEGMENT_TYPE_CACHE_DATA` is visible here, suggesting segment typing is extensible even if this subset only uses cache-data segments.
