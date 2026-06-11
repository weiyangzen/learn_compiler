# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_switchdev.c

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_switchdev.c`
- Purpose: implements Spectrum bridge/switchdev integration: bridge device/port lifecycle, VLAN/FID mapping, multicast MDB offload, VXLAN bridge integration, FDB learning/notification handling, and switchdev notifier plumbing.
- Important symbols: `struct mlxsw_sp_bridge`, `mlxsw_sp_bridge_device`, `mlxsw_sp_bridge_port`, and `mlxsw_sp_bridge_vlan` form the in-memory bridge model; `mlxsw_sp_bridge_ops` abstracts 802.1Q, 802.1D, and 802.1ad behavior; `mlxsw_sp_switchdev_event_work` defers notifier work under RTNL.
- Dependencies: Linux switchdev, bridge, VLAN, VXLAN, rhashtable, workqueue APIs; Spectrum FID/router/NVE/SPAN helpers; register writes via `sfd`, `sfdf`, `sfdat` and others.
- Integration role: this is the control-plane glue between Linux bridge/VXLAN events and hardware tables. It also drives SPAN respin after bridge/FDB/object/attribute changes so mirror destinations stay valid as topology changes.
- Risks: many multi-step update paths have manual rollback logic; failures mid-join can leave subtle state unless every unwind path stays correct. MDB handling mixes refcounts and “mrouter” shadow membership, so the entry-removal predicates are easy to misread. FDB notification processing intentionally deletes hardware entries it cannot map, which is safe operationally but can hide root-cause mapping bugs.
- Study notes: split reading into subsystems: bridge device/port lifecycle, VLAN/FID membership, MDB logic, FDB notification pump, VXLAN-specific switchdev handling. The three `bridge_ops` variants are the key abstraction boundary.
