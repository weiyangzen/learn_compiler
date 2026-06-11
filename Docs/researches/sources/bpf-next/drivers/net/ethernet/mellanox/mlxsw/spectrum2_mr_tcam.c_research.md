# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_mr_tcam.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_mr_tcam.c`
- Purpose: Spectrum-2 multicast-router TCAM backend. It owns IPv4/IPv6 MR ACL rulesets, binds their ACL group IDs to multicast-router hardware, and exposes `mlxsw_sp2_mr_tcam_ops`.
- Important symbols: `struct mlxsw_sp2_mr_tcam` stores `flow_block` plus `ruleset4`/`ruleset6`; `mlxsw_sp2_mr_tcam_bind_group()` programs `PEMRBT`; `mlxsw_sp2_mr_tcam_rule_parse4/6()` map MR route keys into AFK elements; route ops create, destroy, and action-update ACL rules keyed by `route_priv`.
- Dependencies/integration: builds directly on generic ACL APIs from `spectrum_acl.c` and MR profile support in `spectrum_acl_tcam.c`; key fields rely on AFK element definitions from flex-key support; hardware programming goes through `mlxsw_reg_write()`.
- Risks: protocol switches fall through to `NULL`/`WARN_ON`; IPv6 VRID and address slicing is manual and hardware-layout-sensitive; `route_update()` depends on `route_create()` having already stored `mr_route->mr_tcam`; no tests are visible here, so correctness is mostly in register and key-field alignment.
- Study notes: note the ordering rule in init: rulesets are allocated first, then groups are bound before routes are inserted. IPv4 uses one VRID field, IPv6 splits VRID across three elements.
