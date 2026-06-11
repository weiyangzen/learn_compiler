# Research: sources/binutils-gdb/gas/testsuite/gas/arc/pcl-relocs.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/pcl-relocs.s`
Purpose: ARC `@pcl` relocation generation test. Important symbols/config: `.cpu HS`, `add`, `ldd`, `ld` using `@var@pcl`. Dependencies: PCL-relative relocation emission for ALU and load ops. Integration role: ABI/tooling-relevant check for PC-relative data references. Risks/study: only reloc syntax matters; `@var` is intentionally undefined.
