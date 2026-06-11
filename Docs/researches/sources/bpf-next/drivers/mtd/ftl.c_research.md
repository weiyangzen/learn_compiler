# Research: sources/bpf-next/drivers/mtd/ftl.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/ftl.c`
- Purpose: MTD block-translation layer implementing the PCMCIA FTL on top of raw erase-unit flash, exposing a 512-byte-sector block device via `mtd_blktrans`.
- Important symbols: `partition_t` stores FTL metadata, virtual block map, erase-unit info, transfer-unit info, BAM cache, and on-media header; `scan_header()` locates/validates the FTL header; `build_maps()` reconstructs logical-to-physical mappings from erase-unit headers and BAMs; `reclaim_block()` selects a transfer unit and a victim erase unit for garbage collection; `ftl_read()/ftl_write()/ftl_discardsect()` implement sector I/O atop the mapping tables.
- Dependencies: `mtd_blktrans`, on-flash FTL structures/macros from `linux/mtd/ftl.h`, MTD read/write/erase/sync APIs.
- Integration role: Legacy format support layer that lets FTL-formatted flash appear as a block device while doing wear leveling and garbage collection in software.
- Risks/study notes: media format parsing is strict and assumes MTD erasesize matches header geometry; many recovery/error paths log and abort rather than repairing inconsistencies; reclaim heuristics are simple and probabilistic (`shuffle_freq`) rather than optimal; code mixes old conventions and direct structure assumptions, so endian and offset details need careful reading.
