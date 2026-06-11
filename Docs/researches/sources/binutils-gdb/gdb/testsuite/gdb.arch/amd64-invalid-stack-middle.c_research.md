# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-middle.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-middle.c`
Source counterpart for the invalid-stack-middle test: it manufactures an unmapped pointer via `mmap`/`munmap`, passes it through `func1`→`func2`, and hits `breakpt` deeper in the chain. Important helpers are `make_invalid_ptr`, the linear call stack, and assertions around `MAP_FAILED`/`munmap`. Integration role is to define the control-flow and invalid pointer provenance, while the paired `.S` injects the bad unwind semantics. Study note: by itself the C source is ordinary; the real risk comes from the assembly-side CFI mutation.
