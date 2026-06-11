# Research: sources/binutils-gdb/ld/testsuite/ld-arc/relax-local-pic.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arc/relax-local-pic.s`
ARC local-PIC relaxation test. `_start` loads `a_in_other_thread` via GOTPC then stores through it; the symbol is actually defined locally in `.data`. Integration role is checking whether the linker can relax a GOT indirection to local access under PIC. Risk/study: symbol name hints at thread-local assumptions, but visible code is ordinary data.
