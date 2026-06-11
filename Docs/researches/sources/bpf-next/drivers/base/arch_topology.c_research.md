# Research: sources/bpf-next/drivers/base/arch_topology.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/base/arch_topology.c`
Purpose: generic CPU topology, capacity, and frequency-invariance infrastructure. Important symbols are per-CPU `sft_data`, `arch_freq_scale`, `hw_pressure`, `cpu_topology[]`, topology parsers for OF/ACPI, and helpers like `topology_set_scale_freq_source()`, `topology_update_hw_pressure()`, `update_siblings_masks()`, `init_cpu_topology()`.

Dependencies/integration: hooks into cpufreq, ACPI CPPC, OF cpu-map parsing, scheduler domain rebuilding, cacheinfo, and NUMA masks from elsewhere in the driver core. Risks/study notes: this file mixes early-boot discovery with runtime updates, so partial topology/capacity parses are explicitly discarded on error to avoid inconsistent scheduler state.
