# Research: sources/bpf-next/net/openvswitch/vport-netdev.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport-netdev.h`
- Purpose: public internal header for generic netdevice-backed vport helpers.
- Important symbols: `ovs_netdev_get_vport()`, `ovs_netdev_link()`, `ovs_netdev_detach_dev()`, `ovs_netdev_tunnel_destroy()`, init/exit hooks.
- Dependencies: includes `linux/netdevice.h`, `linux/rcupdate.h`, and `vport.h`.
- Integration role: shared by tunnel vport modules and internal OVS code.
- Risks: small surface, but these functions are lifecycle-critical and RTNL/RCU sensitive per implementation.
- Study notes: split exists so tunnel-specific modules can reuse common attachment logic.
