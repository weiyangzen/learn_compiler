# Research: sources/binutils-gdb/ld/testsuite/ld-vsb/hidden2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vsb/hidden2.s`
Assembler hidden-symbol data test. It declares hidden global object `foo` and emits a self-reference via `.dc.a foo`. Integration checks hidden symbol relocation/address materialization. Study note: simple but directly probes non-default visibility on a data symbol.
