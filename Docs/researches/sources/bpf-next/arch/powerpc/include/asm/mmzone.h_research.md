# Research: sources/bpf-next/arch/powerpc/include/asm/mmzone.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mmzone.h`
Very small NUMA/memory-hotplug declarations. On NUMA builds it exposes `numa_cpu_lookup_table`, `node_to_cpumask_map`, and memory-hotplug max helpers; otherwise `memory_hotplug_max()` defaults to `memblock_end_of_DRAM()`. Integration role is arch-specific glue for generic memory/NUMA code. Risk/study note: there is almost no policy here; it is mostly declaration surface.
