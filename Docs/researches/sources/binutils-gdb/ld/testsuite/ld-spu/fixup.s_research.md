# Research: sources/binutils-gdb/ld/testsuite/ld-spu/fixup.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-spu/fixup.s`
SPU fixup/relocation test combining globals, weak undefined `undef`, and many pointer initializers in `.data`. Symbols `before`, `after`, `loc`, `glob`, `_start`, and `_end` create forward/backward references and global-vs-local addresses inside data blocks. Integration is linker fixup correctness for assorted absolute relocations. Study note: the layout is deliberately dense to expose address rewriting issues.
