# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-call36-so.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-call36-so.s`
Purpose: Shared-object counterpart to the previous `call36` matrix. Important symbols/config: same binding/visibility cases plus global undefined `gud`. Integration/risk/study: expected direct-vs-PLT behavior differs in DSOs, so this file isolates symbol-preemptibility rules under `call36`.
