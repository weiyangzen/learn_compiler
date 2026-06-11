# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_cluster.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_cluster.h`
Purpose: match payload for packet clustering decisions. Important symbols: `XT_CLUSTER_F_INV`, `xt_cluster_match_info`, `XT_CLUSTER_NODES_MAX`. Integration role: consistent-hash style distribution across cluster nodes; risks/study notes: `node_mask` and `total_nodes` semantics must remain aligned with kernel hashing code.
