# Research: sources/binutils-gdb/gdb/observable.h

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/observable.h`
Purpose: declares GDB’s typed observer channels for lifecycle, inferior/thread, breakpoint, UI, and target events. Important symbols: dozens of `observable<...>` externs such as `normal_stop`, `new_objfile`, `free_objfile`, `thread_exit`, `inferior_forked`, `memory_changed`, and `target_pre_wait/post_wait`. Dependencies/integration: depends on `gdbsupport/observable.h` and forward declarations for many core types; it is the internal publish/subscribe contract across subsystems. Risks/study notes: signatures encode event semantics precisely, so changing parameter types/order would ripple widely; comments are the main documentation of event timing guarantees.
