# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_flow.c

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_flow.c`
- Purpose: tc block binding layer for Spectrum flower and matchall offload, tracking per-block bindings and dispatching classifier callbacks.
- Important symbols:
  - `mlxsw_sp_flow_block_create/destroy()` manage the software block object with binding list, mall list, owning `mlxsw_sp`, and `net`.
  - `mlxsw_sp_flow_block_bind/unbind()` attach a shared flow block to a specific port/direction and optionally bind an ACL ruleset if one already exists.
  - `mlxsw_sp_flow_block_cb()` dispatches tc setup requests to `mlxsw_sp_mall_*` or `mlxsw_sp_flower_*`.
  - Global `mlxsw_sp_block_cb_list` is the driver callback list exposed to tc block infrastructure.
- Integration role:
  - `mlxsw_sp_setup_tc_block_clsact()` is the entry point for ingress/egress clsact block bind/unbind on a port.
  - Flow blocks can be shared across ports; binding records keep per-port directionality while a single tc block callback owns the shared object.
  - ACL ruleset binding is conditional on block state (`ruleset_zero`), while MALL binding is always attempted first.
- Dependencies: Linux flow block / tc offload APIs, Spectrum ACL/flower/mall subsystems, `netlink_ext_ack` for direction-specific blocker messages.
- Risks / study notes:
  - Binding validation rejects ingress or egress attachment if the block already contains unsupported rules for that direction.
  - Lifetime spans both tc block callback refcounting and internal binding list membership; unbind paths must keep them in sync.
  - `mlxsw_sp_setup_tc_block_unbind()` only removes callback registration when the shared block refcount drops to zero.
