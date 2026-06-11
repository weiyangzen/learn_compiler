# Research: sources/bpf-next/include/asm-generic/topology.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/topology.h`
- Purpose: generic non-NUMA topology defaults.
- Key symbols: fallback `cpu_to_node`, `cpu_to_mem`, `cpumask_of_node`, `pcibus_to_node`, `cpumask_of_pcibus`, `set_*` no-ops.
- Dependencies/integration: used by scheduler, memory policy, and PCI locality code when NUMA is absent or memoryless-node support is absent.
- Risks/study notes: defaults collapse topology to node 0 or “all CPUs”; locality-sensitive code must tolerate that.
