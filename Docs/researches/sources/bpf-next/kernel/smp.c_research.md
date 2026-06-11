# Research: sources/bpf-next/kernel/smp.c

Source group: `group-003936-341bfab8a4c5`
Grouped report: `Docs/researches/groups/group-003936-341bfab8a4c5_research.md`

## `sources/bpf-next/kernel/smp.c`
- Purpose: generic SMP cross-CPU call infrastructure for queuing and executing IPI-driven callbacks, plus CPU bringup helpers and a few utility APIs built on top.
- Important symbols/config: per-CPU `struct call_function_data`, `call_single_queue`, `generic_exec_single()`, `__flush_smp_call_function_queue()`, `smp_call_function_single()`, `smp_call_function_many()`, `on_each_cpu_cond_mask()`, `kick_all_cpus_sync()`, and `smp_call_on_cpu()`. `CONFIG_CSD_LOCK_WAIT_DEBUG` adds the CSD stall diagnostics, boot param `csdlock_debug=`, and timeout/panic module params.
- Dependencies: relies on per-CPU llists, architecture-specific IPI send hooks, scheduler wakeup machinery (`sched_ttwu_pending`), CPU hotplug/offline paths, workqueues, and hypervisor vCPU pinning for `smp_call_on_cpu()`.
- Integration role: this is the shared backend for “run this callback on another CPU” operations. Work is queued as `call_single_data_t`, flushed in IPI context, and split by type so synchronous waiters are serviced first.
- Risks: API context rules matter. Several entry points warn against disabled interrupts or non-task context because the same per-CPU CSD storage is reused and can deadlock. CPU-offline handling is explicitly defensive: dying CPUs flush queued callbacks before disappearing.
- Study notes: understand `CSD_FLAG_LOCK` ownership first. The queue flush has three phases: synchronous CSDs, non-sync callbacks/irq_work, then `TTWU` batching. `smp_call_function_many_cond()` is the main fan-out engine; most higher-level helpers reduce to it with different masks and wait/local flags.
