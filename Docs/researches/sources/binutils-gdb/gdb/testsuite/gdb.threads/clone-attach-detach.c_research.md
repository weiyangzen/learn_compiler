# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/clone-attach-detach.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/clone-attach-detach.c`
Purpose: attach/detach test using raw `clone`-created thread-like entities. Important symbols: `STACK_SIZE`, global `clone_pid`, `clone_fn`, `CLONE_FLAGS`, `__clone2` on IA-64; dependencies `sched.h`, `wait`-style kernel threading semantics. Integration role: bypasses pthread abstractions and exposes low-level clone state to GDB. Risk: Linux/arch-specific behavior and manual stack allocation.
