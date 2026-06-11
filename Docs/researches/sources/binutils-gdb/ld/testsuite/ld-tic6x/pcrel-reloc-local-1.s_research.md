# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-local-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-local-1.s`
Local PC-relative relocation test with labels `f1` and `f2` in a separate text section. It exercises `addkpc`, `b`, `bdec`, and `bnop` to those local labels. Integration is same as global case but with local cross-section resolution. Study note: cross-section locals are useful for testing section-placement-sensitive ranges.
