# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/partial-link-align-a.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/partial-link-align-a.s`
Purpose: Minimal producer of a `la.local` relocation against section symbol `.text`. Important symbols/config: single `la.local $t0, .text`. Integration/risk/study: meant for partial-link alignment behavior when combined with another object; the section symbol reference is the interesting part.
