# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-ttext.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-ttext.s`
Purpose: Overflow testcase where pass-0 relaxation becomes invalid after pass-1 alignment deletions. Important symbols/config: `.align 14` twice, `la.local $t2, a`, target `a` in separate text section. Integration/risk/study: comments give exact address arithmetic; this is a pass-order correctness check.
