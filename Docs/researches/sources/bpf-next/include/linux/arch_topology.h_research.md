# Research: sources/bpf-next/include/linux/arch_topology.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/arch_topology.h`
- Purpose: common API for CPU topology, capacity/frequency invariance, and hardware-pressure tracking.
- Important symbols: per-CPU refs/scales (`capacity_freq_ref`, `arch_freq_scale`, `hw_pressure`), setters/getters, `enum scale_freq_source`, `struct scale_freq_data`, `struct cpu_topology`, and topology access macros under `CONFIG_GENERIC_ARCH_TOPOLOGY`.
- Dependencies/integration: ties scheduler/topology code to arch firmware parsing (`device_node`, ACPI helpers elsewhere), cpumasks, and per-CPU storage.
- Risks/study notes: much behavior is config- and architecture-dependent; callers on non-generic builds get very little. Study the difference between static topology IDs and dynamic frequency/hw-pressure scaling, since both affect scheduler capacity but come from separate mechanisms.
