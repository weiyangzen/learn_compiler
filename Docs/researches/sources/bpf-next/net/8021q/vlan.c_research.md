# Research: sources/bpf-next/net/8021q/vlan.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlan.c`
- Purpose: main VLAN module entry point plus device registration/unregistration, ioctl compatibility path, per-net init, and netdevice notifier handling.
- Important symbols: `register_vlan_dev()`, `unregister_vlan_dev()`, `vlan_check_real_dev()`, `register_vlan_device()`, `vlan_device_event()`, `vlan_ioctl_handler()`, `vlan_proto_init()`, `vlan_cleanup_module()`.
- Dependencies: `vlan.h`, `vlanproc.h`, rtnetlink, notifier chain, proc, GVRP/MVRP helpers, net namespace infrastructure.
- Integration role: creates VLAN netdevices over Ethernet underlays, maintains links to real devices, responds to underlay events (MTU/address/feature/up-down/unregister), manages automatic VID 0 filter programming, and exposes legacy ioctl control.
- Risks: many state transitions rely on RTNL and correct `vlan_info` lifetime; underlay unregister path must cope with `vlan_info` disappearing on last VID. Legacy ioctl path is still mutating live state and should be read with that compatibility burden in mind.
- Study notes: first VLAN on a real device initializes GVRP/MVRP applicants; last VLAN tears them down. `NETDEV_PRE_TYPE_CHANGE` explicitly blocks underlay type changes while VLANs exist.
