# Research: sources/bpf-next/arch/mips/include/asm/topology.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/topology.h`
- SMP topology mapping helpers exposing package/core/sibling relationships from `cpu_data[]`.
- Key macros: `topology_physical_package_id`, `topology_core_id`, `topology_core_cpumask`, `topology_sibling_cpumask`, plus `cpu_primary_thread_mask`.
- Study note: purely arch-to-generic topology glue; correctness depends on populated `cpu_data` and cpumask arrays.
