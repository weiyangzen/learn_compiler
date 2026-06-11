# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-bg-decr-pc-switch-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-bg-decr-pc-switch-thread.c`
Purpose: background-step regression around breakpoint PC fixup and thread switching. Important symbols: architecture-sized `NOP` macro, worker `thread_function` with breakpointed NOP, `alarm(300)`. Integration role: very small instruction window exposes incorrect PC decrement/fixup handling. Risk: architecture sensitivity is explicit in the `NOP` definition.
