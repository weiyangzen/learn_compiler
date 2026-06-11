# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-rehidden-pic.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-rehidden-pic.s`
PIC locality test centered on `.hidden foo_rehidden`. Same call matrix as the hidden variant, but applied to a symbol made hidden in this TU despite an external definition elsewhere. Integration checks relinking/visibility override effects. Risk/study: “rehidden” is the interesting state transition.
