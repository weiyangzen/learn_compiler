# Research: sources/bpf-next/net/bridge/br_mst.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_mst.c`
Purpose: Multiple Spanning Tree (MST) support for bridge VLAN instances, including enable/disable, per-MSTI state control, VLAN-to-MSTI mapping, switchdev offload hooks, and netlink encoding/parsing.

- Global enable tracking uses `DEFINE_STATIC_KEY_FALSE(br_mst_used)`, `br_mst_enabled`, `br_mst_set_enabled`, and `br_mst_uninit`. Enabling MST is blocked while any bridge port already has VLANs configured.
- Query helpers `br_mst_get_info` and `br_mst_get_state` expose VLAN membership and per-port state for a given MST instance identifier (`msti`).
- State propagation is implemented by `br_mst_set_state`, `br_mst_vlan_set_state`, `br_mst_vlan_sync_state`, `br_mst_vlan_set_msti`, and `br_mst_vlan_init_state`. Bridge-master VLANs own `msti`; per-port VLAN state follows either inherited MSTI state or defaults to disabled for new instances.
- Netlink support consists of `br_mst_info_size`, `br_mst_fill_info`, `br_mst_process_one`, and `br_mst_process`, with strict policy validation for `IFLA_BRIDGE_MST_ENTRY_MSTI` and `..._STATE`.
- Integration role: overlays the normal STP port state model with VLAN-scoped MSTI state and coordinates with switchdev via `SWITCHDEV_ATTR_ID_BRIDGE_MST`, `...PORT_MST_STATE`, and `...VLAN_MSTI`. `br_forward.c` and `br_input.c` consult MST-aware helpers during delivery/filtering.
- Risks/study notes: MST state is spread between bridge master VLAN objects and per-port VLAN objects; MSTI `0` is reserved for CST and intentionally handled outside the dedicated switchdev MST state attribute; the static key means feature activation has system-wide fast-path implications.
