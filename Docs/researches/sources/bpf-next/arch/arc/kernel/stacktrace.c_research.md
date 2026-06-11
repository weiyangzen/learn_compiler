# Research: sources/bpf-next/arch/arc/kernel/stacktrace.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/stacktrace.c`
This file provides stack trace APIs on top of the ARC DWARF unwinder when `CONFIG_ARC_DW2_UNWIND` is enabled. `arc_unwind_core()` seeds unwind state for current tasks, trapped contexts, or sleeping tasks switched out in `__switch_to`, then feeds callbacks used by `show_stacktrace()`, `save_stack_trace()`, `save_stack_trace_tsk()`, and `__get_wchan()`. Integration role is debugging, scheduler diagnostics, and perf callchains indirectly. Risk: sleeping-task unwinding depends on specific `__switch_to` prologue/layout assumptions.
