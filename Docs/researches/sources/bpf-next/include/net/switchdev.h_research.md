# Research: sources/bpf-next/include/net/switchdev.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/switchdev.h`
Purpose: switch offload API for bridge/VLAN/FDB/MRP operations and notifications between generic networking and hardware-switch drivers. Important symbols: `switchdev_attr`, `switchdev_obj`, many `SWITCHDEV_ATTR_ID_*` / `SWITCHDEV_OBJ_ID_*` enums, notifier payload structs, and APIs such as `switchdev_port_attr_set()`, `switchdev_port_obj_add/del()`, `switchdev_bridge_port_offload()`, and notifier registration calls. Dependencies/integration: built on `net_device`, notifier chains, bridge/FDB semantics, and optional deferred execution; it provides both active operation APIs and event replay/notification paths. Risks/study notes: behavior changes heavily under `CONFIG_NET_SWITCHDEV`, foreign-device recursion flags matter, and drivers must correctly mark `handled`/`complete` paths to avoid partial offload bugs.
