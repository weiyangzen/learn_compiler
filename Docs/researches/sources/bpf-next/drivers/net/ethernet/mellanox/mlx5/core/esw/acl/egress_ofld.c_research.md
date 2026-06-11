# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/egress_ofld.c

Source group: `group-002563-54ee1025d11a`
Grouped report: `Docs/researches/groups/group-002563-54ee1025d11a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/acl/egress_ofld.c`
- Purpose: default/offloads-mode egress ACL management, including optional priority-tag pop, forward-to-vport rules for bonded vports, and bounce-rule cleanup.
- Important symbols/configuration:
  - `esw_acl_egress_ofld_setup()/cleanup()`: main lifecycle.
  - Forwarding helpers: `esw_acl_egress_ofld_fwd2vport_create/destroy()`.
  - Bounce-rule storage via xarray: `esw_acl_egress_ofld_bounce_rule_destroy()`, `..._bounce_rules_destroy()`.
  - Bonding integration: `mlx5_esw_acl_egress_vport_bond()` / `..._unbond()`.
  - `esw_acl_egress_needed()` limits setup to VF/SF vports.
- Dependencies:
  - Common ACL helpers, eswitch capability checks (`prio_tag_required`, `mlx5_esw_acl_egress_fwd2vport_supported()`), vport objects, flow-rule APIs.
- Integration role:
  - Implements the egress ACL flavor used for offloaded eswitch operation and vport bonding/forwarding scenarios.
  - Allows passive bonded vports to forward all egress traffic into an active vport through ACL programming.
- Risks:
  - Forward-to-vport state must be recreated consistently across bond transitions; stale rules would misroute traffic.
  - Multiple optional groups/rules mean teardown order matters, especially with xarray-backed bounce rules.
- Study notes:
  - The logic is capability-driven: one path for prio-tag popping, another for vport forwarding, and they can coexist.
