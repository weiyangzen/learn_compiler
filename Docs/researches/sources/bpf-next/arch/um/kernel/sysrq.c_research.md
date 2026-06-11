# Research: sources/bpf-next/arch/um/kernel/sysrq.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/sysrq.c`
Purpose: human-readable stack dump for SysRq/debug paths. Important symbols: `_print_addr()`, `stackops`, `show_stack()`. Dependencies: `dump_trace()` from `stacktrace.c`, stack-pointer helpers, `READ_ONCE_NOCHECK`, and printk formatting. Integration role: prints raw stack contents plus symbolic call trace for a task/current context. Risks/study notes: uses `current->thread.segv_regs` even when inspecting another task if `stack` is null, so captured context can be approximate.
