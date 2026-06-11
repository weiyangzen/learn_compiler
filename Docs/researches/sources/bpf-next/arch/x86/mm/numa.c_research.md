# Research: sources/bpf-next/arch/x86/mm/numa.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/numa.c`
- Purpose: common x86 NUMA discovery and fallback initialization for both 32-bit and 64-bit kernels.
- Important symbols/config: early boot param parser `numa_setup()`, APICID/node mapping `__apicid_to_node`, early/permanent CPU-node maps, `setup_node_to_cpumask_map()`, `numa_register_nodes()`, `x86_numa_init()` fallback chain (ACPI, AMD, OF, dummy), and debug/per-CPU helpers under `CONFIG_DEBUG_PER_CPU_MAPS` and `CONFIG_NUMA_EMU`.
- Dependencies/integration/risks/study notes: integrates with memblock NUMA assignment, SRAT/HMAT/OF providers, CPU topology, and node online-state management. Risk is ordering: node online marking and `cpu_to_node` setup happen before some generic subsystems exist, so several comments document temporary online-node hacks.
