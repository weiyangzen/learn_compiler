# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldrs.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldrs.s`
Purpose: positive LDRS group relocation coverage. Important symbols/config: legal `±255` addends on halfword/doubleword/signed-byte loads with local and external symbols. Dependencies: relocation emission for narrow-offset load/store families. Integration role: acceptance corpus for these relocation classes. Risks/study: comments document the 8-bit limit.
