# Research: sources/bpf-next/arch/x86/include/asm/numa.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/numa.h`
- Purpose: x86 NUMA topology helper declarations.
- Key symbols/config: `numa_off`, raw APIC-to-node map `__apicid_to_node`, parsed node masks, `set_apicid_to_node()`, `numa_cpu_node()`, CPU add/remove hooks, `num_phys_nodes()`.
- Dependencies/integration: used during topology discovery and CPU hotplug; tied to APIC IDs and `asm/topology.h`.
- Risks: raw map may be overridden by arch logic on 32-bit, so comments warn to use accessors rather than direct array reads.
- Study notes: mostly glue for NUMA discovery and maintenance.
