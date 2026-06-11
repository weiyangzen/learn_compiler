# Research: sources/bpf-next/arch/loongarch/kernel/topology.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/topology.c`
- Minimal topology helper file: currently only exposes hotplug eligibility.
- Under `CONFIG_HOTPLUG_CPU`, `arch_cpu_is_hotpluggable(int cpu)` returns `!io_master(cpu)`.
- Dependency is `io_master()` from LoongArch boot/topology support.
- Integration role is policy: CPUs marked I/O masters are protected from generic CPU hotplug.
- Study note: no topology discovery logic lives here; it is separated into SMP setup and firmware parsing elsewhere.
