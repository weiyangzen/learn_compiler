# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/eswitch_offloads_termtbl.c

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/eswitch_offloads_termtbl.c`
- **Purpose/integration:** Implements shared “termination tables” for eswitch FDB offloads when a rule needs RX VLAN push or uplink hairpin behavior that cannot live directly on the original FTE. `mlx5_eswitch_add_termtbl_rule()` rewrites eligible vport destinations to flow-table destinations and installs the real terminal action in a 1-entry FDB termination table.
- **Key symbols/deps:** `struct mlx5_termtbl_handle` caches `{flow_act,dest}` to `termtbl/rule/ref_count`; hash/compare use `jhash`, VLAN fields, vport number/VHCA, and optional `pkt_reformat`. Depends on flow-steering APIs from `fs_core.h`/`linux/mlx5/fs.h`, eswitch state (`esw->offloads.termtbl_tbl`, mutex), and TC attrs from `en_tc.h`.
- **Risks/study notes:** `mlx5_eswitch_termtbl_actions_move()` mutates the caller’s `flow_act` in place and relies on revert logic on failure; `mlx5_eswitch_termtbl_put()` drops the mutex before destroying hardware, so lifetime correctness depends on refcount reaching zero only once; compare/hash include raw `pkt_reformat` object bytes, so object layout stability matters.
