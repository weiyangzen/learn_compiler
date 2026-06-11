# Research: sources/binutils-gdb/ld/testsuite/ld-spu/pic.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-spu/pic.s`
SPU PIC relocation corpus. `_start` computes a PIC base via self-call, then materializes/adjusts many symbol addresses (`before`, `after`, `_start`, `_end`, `undef`, `ext`, `loc`, `glob`) using `.reloc .,SPU_ADD_PIC,...`, performs absolute-call tests via `hbrr`/`brsl`, and emits corresponding data relocations. Integration is low-level PIC relocation correctness and addend application. Risk/study: `.reloc` directives explicitly force relocation kinds, making this a strong reference file.
