# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-shadow-stack.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-shadow-stack.c`
Small stepping fixture for shadow-stack displaced-step tests. `call2` returns 42 at a marked breakpoint, `call1` tail-calls into `call2`, and `main` inserts a leading `nop` before `call1` to stabilize the post-`runto_main` PC. No dependencies beyond standard C and inline asm. Study note: comments show the file is about deterministic stop placement, not algorithmic behavior.
