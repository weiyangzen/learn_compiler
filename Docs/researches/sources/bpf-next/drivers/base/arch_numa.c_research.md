# Research: sources/bpf-next/drivers/base/arch_numa.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/base/arch_numa.c`
Purpose: generic NUMA initialization and CPU/node mapping support used by architectures opting into `GENERIC_ARCH_NUMA`. Important symbols are `cpu_to_node_map`, `node_to_cpumask_map`, `arch_numa_init()`, `dummy_numa_init()`, `numa_init()`, and helpers for early CPU/node association and percpu setup.

Dependencies/integration: consumes memblock, ACPI NUMA or OF NUMA init paths, and populates node masks / `NODE_DATA()` used broadly by the memory scheduler core. Risks/study notes: failure handling falls back to a single fake node covering all DRAM; command-line `numa=off` and `numa=fake=` behavior is parsed very early and changes later topology semantics.
