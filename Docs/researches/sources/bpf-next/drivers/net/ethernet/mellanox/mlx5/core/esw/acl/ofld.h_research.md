# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ofld.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/ofld.h`
Purpose: exports offloads-mode ACL APIs plus small capability helpers and `CONFIG_MLX5_ESWITCH` stubs. Important symbols are ingress/egress setup/cleanup, bond/unbond hooks, vport metadata update, drop-rule APIs, and inline `mlx5_esw_acl_egress_fwd2vport_supported()` which gates a hardware path on mode, metadata matching, and `egress_acl_forward_to_vport`; risk/study note is that compile-time stubs silently turn some operations into no-ops, so callers rely on Kconfig rather than link errors.
