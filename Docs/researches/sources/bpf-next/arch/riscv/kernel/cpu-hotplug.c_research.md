# Research: sources/bpf-next/arch/riscv/kernel/cpu-hotplug.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/cpu-hotplug.c`
- Purpose: RISC-V CPU hotplug disable/offline/dead handling layered over `cpu_ops`.
- Important symbols: `cpu_has_hotplug()`, `__cpu_disable()`, `arch_cpuhp_cleanup_dead_cpu()`, `arch_cpu_idle_dead()`.
- Dependencies: `cpu_ops->cpu_stop/cpu_is_stopped`, topology/NUMA removal, IPI disable, IRQ migration, hotplug core.
- Integration role: architecture hooks used by generic CPU hotplug state machine.
- Risks: firmware stop verification is optional and advisory; cleanup warns but cannot recover if `cpu_is_stopped()` says the hart may still be running.
- Study notes: offlining marks CPU offline before firmware stop and migrates interrupts away.
