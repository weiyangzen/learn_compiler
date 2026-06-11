# Research: sources/bpf-next/kernel/stop_machine.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/stop_machine.c`
- Purpose: per-CPU stopper-thread infrastructure and high-priority CPU quiescing APIs (`stop_one_cpu`, `stop_two_cpus`, `stop_machine`, etc.).
- Important symbols: `cpu_stopper`, `cpu_stop_done`, `cpu_stop_work`, `multi_stop_data`, `multi_cpu_stop()`, `stop_cpus()`, `cpu_stop_threads`, `stop_machine_from_inactive_cpu()`.
- Dependencies/config: uses `smpboot` per-CPU threads, completions, atomic state machine sync, CPU masks, hard IRQ control, and optional SMT helper `stop_core_cpuslocked()`.
- Integration role: provides the kernel’s “run callback while CPUs are monopolized/stopped” mechanism, used by hotplug and invasive synchronization paths.
- Risks: deadlock avoidance is explicit and subtle (`stop_cpus_in_progress`, ordered double-locking, busy waits); callbacks must not sleep; return-value aggregation is lossy (`done->ret` stores a nonzero result, not a full set); online/offline transitions can cause `-ENOENT`.
- Study notes: stopper thread is named `"migration/%u"` here and is self-parking; the multi-stop protocol advances through `PREPARE -> DISABLE_IRQ -> RUN -> EXIT` via atomic acknowledgements.
