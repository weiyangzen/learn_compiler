# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_switchdev.c

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_switchdev.c`
- Linux switchdev/bridge integration for ICSSM switch mode. It handles STP state changes, user FDB add/del requests, MDB programming for multicast, and asynchronous workqueue execution under RTNL.
- Important symbols: `icssm_prueth_sw_attr_set()` applies `SWITCHDEV_ATTR_ID_PORT_STP_STATE`; `icssm_prueth_sw_switchdev_event()` handles notifier events and queues work; `icssm_prueth_switchdev_obj_add/del()` update multicast filter bins; `icssm_prueth_sw_register_notifiers()` wires the notifier blocks.
- Dependencies: Linux switchdev notifier APIs, `icssm_prueth_switch.c` FDB helpers, multicast hash/filter helpers from `icssm_prueth.c`, and the FDB table abstraction.
- Integration role: this is the control-plane path that turns Linux bridge/switchdev operations into PRU shared-memory FDB and multicast-filter updates.
- Risks/study notes: FDB offload logic is MAC-centric in visible code; VLAN IDs are logged/carried in switchdev structures but no VID-specific hardware programming is visible here. MDB deletion only suppresses bin clearing when another bridge MC address hashes to the same bin, so hash collisions directly affect correctness.
