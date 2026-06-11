# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-section-align-overflow.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-section-align-overflow.s`
Purpose: Reproduces relaxation overflow caused by deleted alignment NOPs and section alignment asymmetry. Important symbols/config: `.align 3`, `.fill 0x1ffff0`, cross-section `la.local $t0, .L1`, `.t.a` and `.t.b`. Integration/risk/study: the comments explain a two-pass scenario where the first pass relaxes but the second changes PC without moving target enough, creating overflow.
