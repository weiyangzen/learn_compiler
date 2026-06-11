# Research: sources/bpf-next/drivers/net/macvlan.c

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/macvlan.c`
- Purpose: MAC-address-based virtual LAN driver implementing multiple switching modes (private, VEPA, bridge, passthru, source), address hashing, multicast/broadcast fanout, netdevice ops, and rtnl link management.
- Important symbols: `struct macvlan_port` and `struct macvlan_dev` drive shared-port vs per-device state; `macvlan_handle_frame()` is the main RX handler; `macvlan_queue_xmit()` and `macvlan_start_xmit()` handle TX; `macvlan_port_create()` / `_destroy()` attach shared lowerdev state; `macvlan_common_newlink()` is the reusable creation path for macvlan/macvtap.
- Dependencies/config: uses rx handler registration on the lower device, RCU hlist lookup by MAC, workqueue-backed broadcast queue, optional netpoll support, VLAN FDB hooks, and hardware L2 forwarding/offload hooks when exposed by the lower device.
- Integration role: core shared implementation for both plain macvlan and macvtap. It mediates all forwarding between lower device traffic and stacked virtual NICs and propagates lowerdev notifier events upward.
- Risks: mode-specific forwarding semantics are easy to misread, especially multicast handling and passthru/source mode address rules; address changes interact with lowerdev unicast filters and RCU hash membership.
- Study notes: the major abstractions are “port” on the lower device and “vlan” child devices. Read `macvlan_common_newlink()`, `macvlan_open()`, `macvlan_handle_frame()`, and `macvlan_queue_xmit()` together.
