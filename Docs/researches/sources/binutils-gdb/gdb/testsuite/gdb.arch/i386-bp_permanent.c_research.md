# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-bp_permanent.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-bp_permanent.c`
Permanent-breakpoint/prologue fixture. `main` calls `standard()`, which is defined in inline assembly as a normal frame setup (`push %rbp`/`mov %rsp,%rbp` or 32-bit equivalent), pushes one callee-saved register, then executes `int3` before `leave`/`ret`. It also abstracts symbol naming via `SYMBOL_PREFIX`. Integration role is testing breakpoint handling inside a canonical prologue with architecture-dependent symbol spelling. Study note: the inline asm body is tiny but exact.
