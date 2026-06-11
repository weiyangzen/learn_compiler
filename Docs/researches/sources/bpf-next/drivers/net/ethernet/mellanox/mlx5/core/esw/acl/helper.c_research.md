# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/helper.c

Source group: `group-002563-54ee1025d11a`
Grouped report: `Docs/researches/groups/group-002563-54ee1025d11a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/helper.c`
- Purpose: shared helper layer for eswitch ACL table, VLAN rule, and flow-group creation/destruction.
- Important symbols/configuration:
  - `esw_acl_table_create()`: allocates ingress/egress vport ACL tables in the correct namespace.
  - Egress VLAN rule/group helpers: `esw_egress_acl_vlan_create()`, `esw_acl_egress_vlan_destroy()`, `esw_acl_egress_vlan_grp_create/destroy()`.
  - Table cleanup helpers: `esw_acl_egress_table_destroy()`, `esw_acl_ingress_table_destroy()`, `esw_acl_ingress_allow_rule_destroy()`.
- Dependencies:
  - Eswitch namespace discovery (`mlx5_get_flow_vport_namespace()`), capability checks for ingress/egress ACL support, flow table/group/rule APIs.
  - Uses vport identity and flags like `MLX5_FLOW_TABLE_OTHER_VPORT`.
- Integration role:
  - Provides the reusable primitives consumed by both legacy and offloads egress ACL implementations.
  - Centralizes the exact match criteria for VLAN-tag ACL entries.
- Risks:
  - Namespace or capability mismatches surface here first; callers rely on these helpers to fail cleanly.
  - The VLAN rule creator hardcodes outer-header CVLAN/VID matching, so semantic changes to VLAN policy need updates here.
- Study notes:
  - This file is the best starting point for the ACL subtree because it defines the shared table/group/rule idioms used by both egress implementations.
