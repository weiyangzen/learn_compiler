# Research: sources/bpf-next/net/bridge/br_switchdev.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_switchdev.c`
- Purpose: switchdev bridge integration layer for offloaded port flags, FDB/VLAN/MDB replay, hardware-domain assignment, and TX-forwarding-offload skb bookkeeping.
- Important symbols/config: `br_switchdev_set_port_flag()`, `br_switchdev_fdb_notify()`, `br_switchdev_port_vlan_add()/del()`, `br_switchdev_port_offload()`, `br_switchdev_port_unoffload()`, `br_switchdev_port_replay()`, `nbp_switchdev_allowed_egress()`, the `hwdom` assignment helpers, and static key `br_switchdev_tx_fwd_offload`.
- Dependencies/integration/risk notes: sits between bridge core data structures and switchdev notifier/object APIs, with MDB replay additionally depending on multicast state and `multicast_lock`. The replay paths are subtle because they coordinate RTNL, RCU, deferred switchdev queues, and per-port offload reference counting.
