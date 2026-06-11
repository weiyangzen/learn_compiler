# Research: sources/binutils-gdb/include/vms/dmt.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/vms/dmt.h`
- Purpose: external Alpha VMS Debug Module Table layouts.
- Important symbols: `vms_dmt_header` for module DST offset/size/psect count and `vms_dmt_psect` for psect address/length.
- Integration role: used when reading or writing VMS debug module indexing metadata.
- Risks/study notes: raw byte-array fields again require explicit conversion; no record type constants are defined here.
