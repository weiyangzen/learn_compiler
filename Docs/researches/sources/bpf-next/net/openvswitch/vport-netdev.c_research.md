# Research: sources/bpf-next/net/openvswitch/vport-netdev.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport-netdev.c`
- Purpose: implements generic netdevice-backed OVS ports and tunnel-port attachment/detachment to the datapath.
- Important symbols: `ovs_netdev_link()`, `netdev_create()`, `netdev_destroy()`, `ovs_netdev_tunnel_destroy()`, `ovs_netdev_get_vport()`, receive hook `netdev_frame_hook()`.
- Dependencies: uses `datapath.h`, `vport.h`, `vport-internal_dev.h`, rtnetlink, netdevice upper/lower linkage, and skb tunnel metadata helpers.
- Integration role: common plumbing for physical NIC ports and tunnel netdevices. It registers an RX handler, links the netdevice under the datapath local device, and funnels ingress packets to `ovs_vport_receive()`.
- Risks: relies on RTNL and RCU ordering; detach path uses memory barriers to coordinate notifier-driven teardown with explicit destroy. `skb_share_check()` is required to avoid corrupting observers like `AF_PACKET`.
- Study notes: ARPHRD_ETHER ingress pushes Ethernet header checksum state back before handing to OVS; tunnel destroy may be triggered both explicitly and by underlying netdev deregistration.
