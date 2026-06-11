# Research: sources/bpf-next/arch/sparc/kernel/process_64.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/process_64.c`
- Purpose: SPARC64 equivalents for idle handling, register dumps, cross-CPU backtraces/PMU snapshots, user window synchronization, signal-time window faulting, thread creation, and task duplication.
- Important symbols: `arch_cpu_idle()`, `arch_cpu_idle_dead()`, `show_regs()`, `arch_trigger_cpumask_backtrace()`, `pmu_snapshot_all_cpus()`, `synchronize_user_stack()`, `fault_in_user_windows()`, `copy_thread()`, `arch_dup_task_struct()`, `__get_wchan()`.
- Key behavior: hypervisor idle path manually toggles `PSTATE_IE` and uses `sun4v_cpu_yield()`; `copy_thread()` handles 32-bit and 64-bit stacks, supports kernel threads, preserves `utraps`, and switches clone3 to regular Linux child return semantics.
- Dependencies/integration: tied to sun4u/sun4v CPU modes, `thread_info` window buffers, FPU save state, PMU `pcr_ops`, sysrq registration, and `kstack_valid()`.
- Risks/study notes: user window flush/copy paths can raise `SIGBUS`/`SIGSEGV`; ADI-related `TIF_MCDPER` is propagated lazily in `arch_dup_task_struct()`; global register/PMU snapshot logic polls without strong synchronization and is diagnostic rather than precise.
