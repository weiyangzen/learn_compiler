# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/syscall-0.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/syscall-0.s`
Purpose: Entry stub that calls helper `cc` and then exits via Linux syscall. Important symbols/config: `_start`, `la.global $r20, cc`, `syscall 0` with syscall number 93. Integration/risk/study: paired with `syscall-1.s`; useful for relocation and inter-file control-flow, not libc behavior.
