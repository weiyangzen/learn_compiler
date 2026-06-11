# Research: sources/bpf-next/drivers/mtd/parsers/scpart.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/scpart.c`
Purpose: Sercomm parser combining an on-flash SC PART MAP with DT partition metadata keyed by `sercomm,scpart-id`. Important symbols: signature `sc_part_magic`, `sc_part_desc`, `scpart_find_partmap()`, `scpart_scan_partmap()`, `scpart_parse()`. Dependencies/integration: requires an MTD node with child `partitions`, reads map copies at eraseblock boundaries, matches DT nodes by `sercomm,scpart-id`, and fills labels/flags from DT. Risks/study notes: scanning stops at bad blocks, matching partitions are emitted in DT traversal order rather than flash order, and map entries are invalidated by overwriting `part_id` with `ID_ALREADY_FOUND`.
