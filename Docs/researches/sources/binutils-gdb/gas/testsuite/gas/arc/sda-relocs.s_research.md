# Research: sources/binutils-gdb/gas/testsuite/gas/arc/sda-relocs.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/sda-relocs.s`
Purpose: ARC small-data-area relocation coverage on ARC700. Important symbols/config: `@a@sda` used with `add_s`, `ld_s`, `ldw_s`, `ldb_s`, normal and `.as` loads/stores, and `add gp,@a@sda`. Dependencies: all ARC SDA relocation kinds and immediate-range-specific variants. Integration role: linker/ABI-facing regression for SDA codegen. Risks/study: comments document intended relocation kind per instruction.
