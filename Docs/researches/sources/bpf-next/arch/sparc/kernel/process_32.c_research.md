# Research: sources/bpf-next/arch/sparc/kernel/process_32.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/process_32.c`
- Purpose: SPARC32 process/thread lifecycle, low-level restart/power functions, register dumps, stack walking, FPU state cleanup, and thread creation.
- Important symbols: `sparc_idle`, `pm_power_off`, `scons_pwroff`, `arch_cpu_idle()`, `machine_halt()`, `machine_restart()`, `machine_power_off()`, `show_regs()`, `show_stack()`, `exit_thread()`, `flush_thread()`, `copy_thread()`, `__get_wchan()`.
- Thread creation: `copy_thread()` builds the child trap frame at the top of the kernel stack, supports kernel threads via `args->fn`, clones user stack frames with `clone_stackframe()`, and implements SunOS-style fork/clone return conventions except for `clone3()`.
- Dependencies/integration: depends on PROM reset/power APIs, AUXIO power register access, `thread_info`, `pt_regs`, SPARC PSR/WIM handling, and `ret_from_fork`/`ret_from_kernel_thread`.
- Risks/study notes: FPU save rules diverge for `CONFIG_SMP`; child start state forces interrupts disabled (`PSR_PIL`) to avoid scheduler lock races; user-supplied stack cloning can fail with `-EFAULT`; stack traces are bounded and heuristic.
