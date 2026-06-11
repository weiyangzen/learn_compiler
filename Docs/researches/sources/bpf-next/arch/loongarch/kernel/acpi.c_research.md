# Research: sources/bpf-next/arch/loongarch/kernel/acpi.c

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/acpi.c`
- Purpose/keys: LoongArch ACPI bootstrap and NUMA/CPU-hotplug glue: table mapping/ioremap policy, MADT parsing, processor/EIO PIC discovery, PPTT topology parsing, SRAT CPU affinity handling, hotplug `acpi_map_cpu()/acpi_unmap_cpu()`, and CPU UID lookup.
- Deps/role: integrates ACPI with CPU logical mapping arrays, NUMA node setup, early console fallback, interrupt topology, suspend hook selection, and Loongson platform state.
- Risks/notes: CPU logical/physical mapping is built in multiple passes and tied to boot CPU ID; errors here affect SMP bring-up, NUMA locality, and hotplug. `acpi_os_ioremap()` chooses cacheable vs uncacheable mapping based on `memblock_is_memory()`.
