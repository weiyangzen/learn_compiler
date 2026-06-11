# Research: sources/binutils-gdb/gas/testsuite/gas/visium/rela-1.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/rela-1.s`
Purpose: relocation-bearing cross-section branch/immediate test. Important symbols: sections `.text`/`.text2`, label `label`, `%u/%l label`, `brr`, `bra`. Dependencies/integration: stresses reloc generation for branch and split-address forms across sections. Risks/study: helpful for RELA handling because target label is in a different section.
