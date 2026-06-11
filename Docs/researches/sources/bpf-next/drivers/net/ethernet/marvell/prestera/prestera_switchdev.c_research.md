# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_switchdev.c

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_switchdev.c`
- Purpose: switchdev/bridge/VLAN/MDB/FDB control-plane glue for Prestera. It mirrors Linux bridge and switchdev operations into Prestera hardware and maintains software bookkeeping for bridges, bridge ports, bridge VLAN membership, and MDB state.
- Important symbols/configuration: `prestera_switchdev`, `prestera_bridge`, `prestera_bridge_port`, `prestera_bridge_vlan`, `prestera_port_vlan`, and `prestera_br_mdb_entry`; ageing bounds (`PRESTERA_DEFAULT_AGEING_TIME_MS`, min/max); ordered workqueue `swdev_wq`; event handlers `prestera_switchdev_event()` and `prestera_switchdev_blk_event()`.
- Dependencies: switchdev notifiers, bridge helpers (`br_vlan_enabled`, `br_multicast_enabled`), networking core, Prestera hardware hooks for FDB/VLAN/STP/MDB/bridge operations, and flood-domain/MDB helpers defined elsewhere.
- Integration role: central policy layer for offload. It handles bridge join/leave, VLAN attach/detach, STP state changes, multicast-router semantics, MDB synchronization, and FDB learning/offload notifications between HW and kernel bridge state.
- Risks: large state machine with many coupled lists and refcounts; error unwinding is intricate around VLAN joins and MDB updates; one VLAN-aware bridge per switch is enforced in software; some paths use `WARN_ON()` and continue, which can hide consistency bugs; FDB notifier work copies `addr` dynamically and depends on careful lifetime handling.
- Study notes: two bridge modes are explicit. VLAN-aware bridges use per-port VLAN membership and STP per VID; VLAN-unaware bridges allocate a hardware `bridge_id` and use that as the effective VID for FDB/MDB programming. MDB logic also distinguishes “multicast enabled” from “mrouter exists”, enabling hardware MDB only when both are true.
