# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-so.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-so.s`
Purpose: Minimal shared-object relaxation testcase. Important symbols/config: local label `.L1`, `la.local $r12, .L1`. Integration/risk/study: isolates whether local self-reference relaxes correctly in DSO mode.
