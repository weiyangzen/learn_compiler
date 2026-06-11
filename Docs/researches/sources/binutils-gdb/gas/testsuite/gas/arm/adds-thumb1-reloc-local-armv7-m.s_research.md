# Research: sources/binutils-gdb/gas/testsuite/gas/arm/adds-thumb1-reloc-local-armv7-m.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/adds-thumb1-reloc-local-armv7-m.s`
Purpose: Thumb-1 relocation syntax test on ARMv7-M. Important symbols/config: `#:upper8_15:#bar`, `#:upper0_7:#bar`, `#:lower8_15:#bar`, `#:lower0_7:#bar`, large `.space`. Dependencies: Thumb-1 add-immediate relocation support. Integration role: verifies local symbol split-relocs under v7-M rules. Risks/study: spacing forces nontrivial relocation values.
