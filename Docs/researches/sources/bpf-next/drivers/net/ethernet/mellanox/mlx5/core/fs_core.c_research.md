# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_core.c

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_core.c`
- **Purpose/integration:** Main software flow-steering engine. It defines namespace/prio trees for NIC RX/TX, FDB, RDMA, sniffer, port-selection, and per-vport ACL roots; manages flow table/group/FTE/rule lifecycles; resolves chaining/anchor/root-table updates; and exposes public APIs such as `mlx5_create_flow_table()`, `mlx5_add_flow_rules()`, namespace lookup, reformat/header allocation, and steering-mode devlink control.
- **Key symbols/deps:** Core abstractions are `fs_node` trees with refcounted deletion callbacks, rhashtable-backed FTE/group lookup, `struct mlx5_flow_root_namespace` with backend `cmds`, and chain-aware table discovery (`find_next_chained_ft`, `connect_prev_fts`, `update_root_ft_create/destroy`). Auto-grouping, duplicate-match NO_APPEND handling, and next-prio/next-namespace forwarding are all implemented here on top of `fs_cmd.h` backends.
- **Risks/study notes:** This file is concurrency-dense: locks mix `chain_lock`, per-node rwsems, refcounts, mutexes, RCU lookups, and version counters to avoid stale group/FTE races. Study in layers: tree/node lifetime, namespace construction, table chaining, FTE add/delete path, then special cases like auto groups, duplicate rules, and FDB sub-namespace chains.
