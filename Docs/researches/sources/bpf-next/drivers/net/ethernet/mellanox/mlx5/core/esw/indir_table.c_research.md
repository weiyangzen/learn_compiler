# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/indir_table.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/indir_table.c`
Purpose: creates per-destination indirect FDB tables used for TC flows that need source rewrite and optional decap recirculation before forwarding to a vport. Important symbols are `mlx5_esw_indir_table_needed()`, `..._get()/put()`, the hash-table entry/rule structs, and recirc-rule creation that writes metadata registers then forwards into chain `(0,1,0)`; dependencies include TC flow attrs, chains, modify-header helpers, and FDB flow-table APIs. Integration role is an internal steering workaround for specific uplink-to-VF/SF rewrite cases; risks are refcount/lifetime coupling between `fwd_ref` and `recirc_rule`, vport-key-only hashing despite decap-vs-forward sharing, and dependence on hard-coded two-entry table semantics.
