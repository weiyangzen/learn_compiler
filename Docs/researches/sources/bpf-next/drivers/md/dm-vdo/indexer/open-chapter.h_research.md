# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/open-chapter.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/open-chapter.h`
- Purpose: declares the zoned open-chapter data structure and operations.
- Important symbols: `OPEN_CHAPTER_RECORD_NUMBER_BITS`, packed `struct open_chapter_zone_slot`, flexible-array `struct open_chapter_zone`, and APIs for search/update/delete/close/save/load.
- Integration/risk: bitfield packing and counted flexible array are space-efficient but sensitive to compiler/layout assumptions typical of kernel code.
