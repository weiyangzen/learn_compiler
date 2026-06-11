# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-call16-n32.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-call16-n32.s`
Purpose: N32 caller using `jal` to the three export-class functions. Important symbols/config: PIC prologue via `.cpsetup`, calls to `protected_foo`, `hidden_foo`, `internal_foo`. Integration/risk/study: checks how call relocations differ by symbol class in N32 ABI.
