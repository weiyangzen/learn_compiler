# Research: sources/bpf-next/include/linux/union_find.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/union_find.h`
Purpose: minimal union-find/disjoint-set API. Important symbols are `struct uf_node`, `UF_INIT_NODE`, `uf_node_init`, and the externally implemented `uf_find` and `uf_union`. Integration role is to provide a reusable core-api primitive for connectivity/class-merging problems with rank metadata stored per node. Study note: path compression behavior is not visible here, only implied by the API and docs reference.
