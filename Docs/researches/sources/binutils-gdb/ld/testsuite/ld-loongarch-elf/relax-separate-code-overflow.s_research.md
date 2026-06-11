# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-separate-code-overflow.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-separate-code-overflow.s`
Purpose: Tests relaxation under `-z separate-code`, where `.text` and `.rodata` land in different segments. Important symbols/config: three `la.local` references to `a`/`b`/`c`, large `.fill` gaps, target `c` in `.rodata`. Integration/risk/study: comments say earlier relaxations can make a later `pcaddi` overflow once segment alignment is considered.
