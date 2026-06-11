# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_relax.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_relax.s`
Macro-heavy Thumb-2 relaxation corpus spanning literal loads, sign/zero-extending loads, register-offset forms, post/pre-indexing, `adr/adr.w`, alignment conflicts, and backward/forward local labels. It is a central assembler relaxation fixture; the main risk is wrong size/offset decisions when multiple relaxable instructions and alignments interact.
