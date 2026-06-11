# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/egress_lgcy.c

Source group: `group-002563-54ee1025d11a`
Grouped report: `Docs/researches/groups/group-002563-54ee1025d11a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/egress_lgcy.c`
- Purpose: legacy egress ACL setup for eswitch vports, mainly enforcing VST VLAN behavior with an allow rule plus fallback drop rule.
- Important symbols/configuration:
  - `esw_acl_egress_lgcy_setup()`: main constructor.
  - Group/rule helpers: `esw_acl_egress_lgcy_groups_create/destroy()`, `esw_acl_egress_lgcy_rules_destroy()`.
  - Uses optional `drop_counter` when `MLX5_CAP_ESW_EGRESS_ACL(..., flow_counter)` is available.
  - Table size is fixed to 2 entries: allowed VLAN match, then drop-all.
- Dependencies:
  - Common ACL helpers from `helper.h`, eswitch/vport state, flow table/rule APIs, VLAN steering capability `esw_vst_mode_is_steering()`.
- Integration role:
  - One egress ACL flavor for vports when legacy mode is used; programs per-vport egress filtering and accounting.
- Risks:
  - Cleanup is destructive and reused on partial failures, so vport state fields must stay coherent.
  - Behavior changes if hardware lacks flow-counter support or if VLAN/QoS settings are cleared mid-reconfigure.
- Study notes:
  - Compare with `egress_ofld.c`: this file is stricter, centered on “allow selected VLAN else drop”.
