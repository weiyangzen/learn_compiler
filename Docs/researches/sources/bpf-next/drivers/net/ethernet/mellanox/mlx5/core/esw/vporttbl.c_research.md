# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/vporttbl.c

Source group: `group-002565-1143ebbc748f`
Grouped report: `Docs/researches/groups/group-002565-1143ebbc748f_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/vporttbl.c`
- **Purpose:** Manages cached per-vport FDB flow tables for offloads, keyed by forwarding context so multiple rules can share the same table instance.
- **Important symbols/configuration:** `struct mlx5_vport_key` is the hash key (`chain`, `prio`, `vport`, `vhca_id`, `vport_ns`) and is marked `__packed` so `jhash()` and `memcmp()` see deterministic bytes; `struct mlx5_vport_table` stores the flow table plus a `num_rules` refcount; `esw_vport_tbl_init()` conditionally sets tunnel reformat/decap flags when encap mode is enabled; `mlx5_esw_vporttbl_get()` lazily allocates and hashes a table; `mlx5_esw_vporttbl_put()` decrements usage and destroys the table at zero.
- **Dependencies:** Depends on `eswitch.h` types, mlx5 flow namespace/table APIs, jhash, the eswitch offloads vport-table hash (`esw->fdb_table.offloads.vports`), and `MLX5_CAP_GEN(..., vhca_id)`.
- **Integration role:** Used by offloads code to obtain per-vport forwarding tables for split/mirror forwarding cases without recreating hardware tables per rule.
- **Risks:** The key includes the raw `vport_ns` pointer, so logically identical namespaces with different addresses will not share tables; `esw_vport_tbl_init()` mutates `attr->vport_ns->flags`, which is a visible side effect on caller-owned configuration; correctness depends on callers holding or respecting `vports.lock`.
- **Study notes:** The refcount is `num_rules`, not table users in the abstract; reuse only happens when all key fields, including `vhca_id` and namespace pointer identity, match exactly.
