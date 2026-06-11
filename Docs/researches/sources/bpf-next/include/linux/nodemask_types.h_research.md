# Research: sources/bpf-next/include/linux/nodemask_types.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nodemask_types.h`
- Purpose: base nodemask type and node-count constants.
- Key symbols: `NODES_SHIFT`, `MAX_NUMNODES`, `NUMA_NO_NODE`, `nodemask_t`.
- Dependencies/integration: included by higher-level nodemask APIs.
- Risks/study notes: `MAX_NUMNODES` is compile-time fixed as `1 << NODES_SHIFT`, so large shifts directly inflate bitmap footprint.
