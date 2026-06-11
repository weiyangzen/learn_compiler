# Research: sources/binutils-gdb/gold/testsuite/copy_test_relro.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/copy_test_relro.cc`
Runtime test that copy relocations for read-only/RELRO-like data remain protected after relocation. Symbols `p`, `b`, `q`, `c`, plus local `cp` and `qp` in `.rodata`, are probed with intentional writes caught via `SIGSEGV`; study it as a combined relocation-plus-memory-protection test.
