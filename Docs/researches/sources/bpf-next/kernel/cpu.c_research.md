# Research: sources/bpf-next/kernel/cpu.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/cpu.c`
Purpose: CPU hotplug core, including the hotplug state machine, AP/BP synchronization, sysfs controls, SMT coordination, and global CPU mask bookkeeping.

Important symbols/configuration:
- `struct cpuhp_cpu_state` stores per-CPU hotplug progress, rollback, AP thread state, and sync completions.
- `struct cpuhp_step cpuhp_hp_states[]` defines the ordered hotplug state machine and callback table.
- `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`, `CONFIG_HOTPLUG_SMT`, `CONFIG_HOTPLUG_PARALLEL`, and `CONFIG_PM_SLEEP_SMP` each unlock major subsystems.

Dependencies/integration:
- Integrates with scheduler, RCU, timers, workqueues, IRQ affinity, stop_machine, sysfs/device hotplug, suspend/hibernate, and architecture-specific `__cpu_up/__cpu_disable/__cpu_die` hooks.
- Exposes public synchronization APIs like `cpus_read_lock()/cpus_write_lock()` and dynamic callback registration via `__cpuhp_setup_state*()`.

Risks:
- Rollback logic is complex; failures in “must not fail” states are only warned about and can leave the system in limbo.
- AP/BP synchronization uses multiple state channels (`done_up/down`, `ap_sync_state`, kthreads), so ordering bugs are high impact.
- Several paths special-case partially-online CPUs, frozen tasks, SMT siblings, and sysfs state targets.

Study notes:
- Read around `cpuhp_set_state()`, `cpuhp_reset_state()`, `cpuhp_next_state()`, and `cpuhp_invoke_callback()` first.
- The `cpuhp_hp_states[]` table is the map for understanding bringup/teardown sequencing.
