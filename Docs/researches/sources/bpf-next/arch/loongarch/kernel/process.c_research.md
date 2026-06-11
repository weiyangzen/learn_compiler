# Research: sources/bpf-next/arch/loongarch/kernel/process.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/process.c`
Purpose: core task/thread lifecycle operations: thread start state, fork-copy setup, stack inspection, backtrace IPIs, register dumping, and idle option globals. Important symbols are `start_thread`, `arch_dup_task_struct`, `copy_thread`, `__get_wchan`, `get_stack_info`, `arch_trigger_cpumask_backtrace`, and `loongarch_dump_regs{32,64}`. Dependencies include FPU/LBT ownership helpers, hw breakpoint ptrace hooks, unwind code, VDSO sizing, and task/thread struct fields. Integration role: arch implementation behind fork/clone/exec and debugging helpers. Risks/study notes: `arch_dup_task_struct` selectively memcpy-copies only part of `task_struct` depending on math/LBT use to avoid stale live-register state, which is subtle and tightly bound to thread layout.
