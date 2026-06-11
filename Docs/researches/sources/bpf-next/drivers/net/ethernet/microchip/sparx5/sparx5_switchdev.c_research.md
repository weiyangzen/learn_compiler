# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_switchdev.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_switchdev.c`
- Purpose: switchdev and netdevice notifier integration for bridge membership, bridge flags/STP state, VLAN/MDB offload, FDB event handling, and multicast-router behavior.
- Important symbols: `sparx5_port_attr_set()` handles bridge attrs; `sparx5_port_bridge_join/leave()` move a port between standalone and hardware-bridge modes; MDB helpers allocate/free `struct sparx5_mdb_entry` with multicast PGIDs; ordered workqueue `sparx5_owq` serializes FDB add/del processing.
- Dependencies: Linux switchdev/netdevice notifier APIs, MAC table helpers, VLAN helpers, PGID allocator/update helpers, and bridge state bitmaps kept in `struct sparx5`.
- Integration role: this is the main control-plane offload layer for Linux bridging on Sparx5 ports.
- Risks: only one hardware bridge is supported (`hw_bridge_dev` singleton); MDB bookkeeping mixes list state, PGID masks, and CPU-copy state and depends on correct locking; workqueue is global static rather than per-device.
- Study notes: non-bridged port MACs are learned to `PGID_CPU`; bridge-member multicast sync to CPU is disabled unless explicitly requested; IP multicast flood masks are adjusted separately from generic multicast flood to account for mrouter ports.
