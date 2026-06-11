# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-segment-min.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-segment-min.s`
Purpose: Same segment-overflow test at the minimum overflowing size. Important symbols/config: `.fill 0x1f8000`, target `.L1` in `.data`. Integration/risk/study: paired with `relax-segment-max.s` to bracket the transition point.
