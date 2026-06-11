# Research: sources/bpf-next/include/asm-generic/numa.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/numa.h`
- Purpose: generic NUMA declarations and no-op fallbacks.
- Key symbols/config: `NR_NODE_MEMBLKS`, `node_distance`, `numa_nodes_parsed`, `node_to_cpumask_map`, `cpumask_of_node`, init/add/remove helpers; mostly under `CONFIG_NUMA`, with optional `CONFIG_NUMA_EMU`.
- Dependencies/integration: ties arch NUMA discovery to generic topology/memory setup.
- Risks/study notes: non-NUMA builds collapse many hooks to no-ops/default node 0, so callers must tolerate that.
