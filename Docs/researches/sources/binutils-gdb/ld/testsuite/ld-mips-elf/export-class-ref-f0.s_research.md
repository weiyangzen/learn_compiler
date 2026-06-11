# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-ref-f0.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/export-class-ref-f0.s`
Purpose: Reference-side test that calls `f1` and `f2` via `%call16`, with `f1` visibility configurable by `refv`. Important symbols/config: conditional `.protected/.hidden/.internal f1`, PIC call sequence in `f0`. Integration/risk/study: meant to be assembled with parameterized definitions to test caller-side visibility assumptions.
