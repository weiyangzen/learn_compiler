# Research: sources/bpf-next/arch/sparc/kernel/sysfs.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sysfs.c`
- Purpose: sparc64 CPU/topology sysfs support, including per-CPU cache/clock attributes and optional hypervisor MMU statistics exposure.
- Important symbols: per-CPU `mmu_stats`, `SHOW_MMUSTAT_ULONG`, `mmu_stat_group`, `mmustat_enable`, `cpu_core_attrs`, `register_cpu_online()`, `topology_init()`.
- Dependencies: `cpu_data`, CPU hotplug state machine (`cpuhp_setup_state`), `work_on_cpu()`, and sun4v MMU stat hypervisor calls.
- Integration role: registers `/sys/devices/system/cpu/...` attributes and enables per-CPU hypervisor MMU accounting when supported.
- Risks/study: MMU-stat enable/disable is executed on the target CPU because the HV API is per-strand; hotplug cleanup exists only under `CONFIG_HOTPLUG_CPU`.
