# Research: sources/bpf-next/arch/loongarch/kernel/numa.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/numa.c`
Purpose: NUMA topology setup, per-CPU area placement helpers, CPU↔node mappings, and memory-node initialization. Important symbols are `__cpuid_to_node`, `cpus_on_node`, `setup_per_cpu_areas`, `early_cpu_to_node`, `init_numa_memory`, and `pcibus_to_node`; ACPI NUMA builds use `numa_memblks_init(acpi_numa_init, false)`, otherwise a fake single node. Dependencies include EFI memory enumeration, memblock NUMA APIs, percpu first-chunk allocators, and Loongson topology globals. Integration role: establishes node-local CPU masks and memory PFN ranges before normal page allocator setup. Risks/study notes: fake NUMA path exists only when ACPI is absent; `loongson_sysconf.cores_per_node` is derived from node 0 physical CPU weight, which assumes symmetric topology.
