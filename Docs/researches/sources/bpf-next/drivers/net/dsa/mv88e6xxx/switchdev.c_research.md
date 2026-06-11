# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/switchdev.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/switchdev.c`
- **Purpose:** Bridges hardware “miss violation” events into Linux switchdev notifications by recovering the VLAN/FID context.
- **Key symbols:** `mv88e6xxx_find_vid()` walks the VTU under register lock; `mv88e6xxx_handle_miss_violation()` emits `SWITCHDEV_FDB_ADD_TO_BRIDGE` with `locked = true`.
- **Dependencies/integration:** Uses VTU walking APIs, DSA port/bridge helpers, switchdev notifiers, and RTNL locking.
- **Risks:** Notification depends on finding a VID for the FID; no bridge port means `-ENODEV`; bridge/VTU state races are managed only by register lock plus RTNL around notifier delivery.
- **Study notes:** Narrow integration shim, but important for userspace visibility of port-lock/FDB violation behavior.
