# Research: sources/bpf-next/arch/x86/kernel/dumpstack.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/dumpstack.c`
Provides common x86 stack dumping, opcode/IP display, oops serialization, and die-path handling. Important symbols are stack classification helpers (`in_task_stack()`, `in_entry_stack()`), trace walkers `__show_trace_log_lvl()`/`show_trace_log_lvl()`, register/opcode printers, and oops control flow through `oops_begin()`, `oops_end()`, `die()`, `die_addr()`. Dependencies include unwind APIs, ftrace graph return-address rewriting, KASAN/KMSAN interactions, kexec-on-oops, notifier chains, and console/bust_spinlocks logic. Integration role is core fault-reporting infrastructure shared by many x86 traps; risks are walking concurrently mutating stacks, cross-stack register ordering, and ensuring nested oopses do not deadlock. Study note: reliable vs `?` call-trace markers come from comparison against the unwinder’s expected return slot.
