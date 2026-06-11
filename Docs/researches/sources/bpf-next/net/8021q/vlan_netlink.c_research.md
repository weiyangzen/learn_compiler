# Research: sources/bpf-next/net/8021q/vlan_netlink.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlan_netlink.c`
- Purpose: rtnetlink control plane for VLAN link creation and reconfiguration.
- Important symbols: `vlan_policy`, `vlan_validate()`, `vlan_changelink()`, `vlan_newlink()`, `vlan_fill_info()`, `vlan_link_ops`, `vlan_netlink_init/fini()`.
- Dependencies: netlink attribute validation APIs, `vlan.h`, rtnl link registration.
- Integration role: powers `ip link add ... type vlan` and netlink introspection/update of protocol, VID, flags, and QoS mappings.
- Risks: newlink does partial setup before calling `register_vlan_dev()`, so cleanup paths matter; code explicitly frees egress priority mappings if setup fails. MTU validation is delegated partly to the underlay via `netif_reduces_vlan_mtu()`.
- Study notes: `fill_info()` serializes both ingress and egress QoS mappings by iterating arrays and RCU-linked lists.
