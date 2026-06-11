# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ingress_lgcy.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ingress_lgcy.c`
Purpose: programs legacy-mode per-vport ingress ACL tables enforcing VLAN admission and spoof checking. Key paths are `esw_acl_ingress_lgcy_setup()`, `..._cleanup()`, group builders for four fixed FTE slots, and drop-counter/drop-rule handling via `mlx5_fc_*`; dependencies are MLX5 flow-table macros/APIs, `helper.h`, and legacy ACL state embedded in `vport->ingress.legacy`. Integration role is legacy SR-IOV policy enforcement used by `legacy.c`; main risks are partial-setup rollback complexity, behavior branching on `vst_mode_steering` and `vport_cvlan_insert_always`, and the fact that the allow rule and unconditional drop rule must stay consistent with the four-group layout comment.
