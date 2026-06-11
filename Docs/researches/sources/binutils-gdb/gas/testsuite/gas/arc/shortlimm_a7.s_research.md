# Research: sources/binutils-gdb/gas/testsuite/gas/arc/shortlimm_a7.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/shortlimm_a7.s`
Purpose: short-limm encoding acceptance on ARC700. Important symbols/config: `.cpu ARC700`, `add_s`, `cmp_s`, `mov_s` with `0x1000`. Dependencies: architecture-specific short-literal encoding support. Integration role: verifies ARC700 accepts these immediates in short forms. Risks/study: pairs with HS variant below.
