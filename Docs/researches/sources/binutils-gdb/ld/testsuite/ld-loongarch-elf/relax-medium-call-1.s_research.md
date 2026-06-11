# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-medium-call-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-medium-call-1.s`
Purpose: Manual encoding form of medium-range call relaxation limits. Important symbols/config: explicit `pcaddu18i %call36(...)` + `jirl`, labels `a`/`b`/`c`/`d`, huge `.fill` spacing. Integration/risk/study: comments mark min/max relaxable offsets and overflow cases; useful for understanding raw relocation expansion before macro sugar.
