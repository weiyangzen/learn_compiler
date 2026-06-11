# Research: sources/bpf-next/arch/loongarch/include/asm/topology.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/topology.h`
- Purpose/keys: NUMA and SMP topology helpers including `cpumask_of_node()`, `pcibus_to_node()`, `node_distance()`, LLC/core/sibling masks, and package/core IDs from `cpu_data`.
- Deps/role: used by scheduler, cacheinfo, PCI locality, and generic topology export.
- Risks/notes: `cpumask_of_pcibus()` is a placeholder returning `cpu_online_mask`, so PCI locality is not refined here.
