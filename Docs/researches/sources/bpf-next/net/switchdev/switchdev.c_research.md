# Research: sources/bpf-next/net/switchdev/switchdev.c

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/switchdev/switchdev.c`
- Purpose: implements the switchdev core API: deferred execution queue, notifier chains, object/attribute dispatch, and helper walkers for bridge/LAG/foreign-device propagation.
- Important symbols: deferred queue machinery (`switchdev_deferred_*`), notifier APIs (`register_*`, `call_switchdev_*`), object/attr entry points (`switchdev_port_attr_set`, `switchdev_port_obj_add/del`), duplicate detection (`switchdev_port_obj_act_is_deferred`), and topology-aware helpers like `switchdev_handle_fdb_event_to_device` / `switchdev_handle_port_obj_*`.
- Dependencies: netdevice core, notifier infrastructure, RTNL locking, bridge/LAG topology helpers, and `net/switchdev.h` object/notification definitions.
- Integration role: drivers register notifiers and implement callbacks; bridge/VLAN/MDB/FDB events can then be replayed or propagated down to offloading devices, including stacked configurations and “foreign” bridge-neighbor cases.
- Risks: correctness depends heavily on RTNL being held where asserted; deferred items store copied object payload plus a held `net_device` reference, so struct size/equality logic must stay aligned with supported object types; unsupported object IDs currently hit `BUG()`. The user-facing error helper is unusually descriptive and worth studying for expected failure classes.
