# Research: sources/bpf-next/arch/sparc/include/asm/topology_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/topology_64.h`
Purpose: sparc64 NUMA and CPU-topology helpers. Under `CONFIG_NUMA` it provides `cpu_to_node`, `cpumask_of_node`, PCI-bus-to-node hooks, and `node_distance`; under `CONFIG_SMP` it maps package/core IDs and sibling/core masks from `cpu_data` and exported cpumask tables. Integration is with scheduler load balancing and NUMA locality; risk is dependence on correctly populated `numa_*` and CPU-core sibling maps.
