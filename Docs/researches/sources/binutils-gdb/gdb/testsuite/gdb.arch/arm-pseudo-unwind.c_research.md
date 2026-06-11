# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind.c`
Same harness shape as the legacy version but intended for the non-legacy assembly file. Key symbols are `caller`, `caller_trampoline`, `break_here_c`, and `main`; `target("arm")` again forces ARM-state codegen. Integration role is ordinary glue for the VFP pseudo-unwind test.
