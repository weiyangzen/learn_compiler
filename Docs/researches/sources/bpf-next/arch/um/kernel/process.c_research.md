# Research: sources/bpf-next/arch/um/kernel/process.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/process.c`
- Purpose: UML process/thread/scheduler glue. It tracks current tasks per CPU, allocates stacks, implements context switching around `jmp_buf`, handles thread creation/fork setup, idle behavior, exitcall execution, and a few task/introspection helpers.
- Important symbols: `cpu_tasks[]`, `__switch_to()`, `new_thread_handler()`, `copy_thread()`, `initial_thread_cb()`, `um_idle_sleep()`, `do_uml_exitcalls()`, `arch_align_stack()`, `__get_wchan()`.
- Dependencies/integration: depends on SKAS thread switching, scheduler/task core, register helpers, time-travel sleep, and UML exitcall sections.
- Risks/study notes: kernel threads and forked tasks take different `copy_thread()` paths; execution resumes via nonlocal jumps into handlers; `__get_wchan()` manually walks switch-buffer stack state, so it is fragile and architecture-layout-sensitive.
