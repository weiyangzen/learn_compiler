# Research: sources/bpf-next/arch/arm/kernel/smp.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/smp.c`
- Purpose: generic ARM SMP core: secondary bring-up, IPI setup/dispatch, CPU hotplug, per-CPU info setup, and SMP utility helpers.
- Important symbols/config: `secondary_data`, `smp_set_ops()`, `__cpu_up()`, `secondary_start_kernel()`, IPI enum/handlers, `set_smp_ipi_range()`, `smp_send_stop()`, CPU hotplug hooks, cpufreq notifier.
- Dependencies: platform `smp_operations`, per-CPU CPU-data/topology, IRQ subsystem, MMU/TLB/cache helpers, optional big.LITTLE proc-vtable cloning, NMI backtrace infra.
- Integration role: central architecture SMP runtime used after `setup.c` selects platform or PSCI ops; secondaries enter here and all architected IPI types are handled here.
- Risks: bring-up depends on cache-synchronized `secondary_data`; IPI numbering must fit secure-firmware constraints; CPU hotplug return path from `cpu_die()` is unusual and platform-sensitive.
- Study notes: `secondary_start_kernel()` switches away from the identity map before exclusive accesses, then makes the CPU online only after IPI setup and delay calibration.
