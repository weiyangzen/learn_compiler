# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-local-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-local-1.s`
Local-symbol C6x GOT relocation test for symbol `a` in `.data`. Purpose is seeing whether the linker permits/optimizes GOT access to a local data symbol. Integration is DSBT/GOT handling for non-global bindings. Study note: local GOT references can often relax more aggressively.
