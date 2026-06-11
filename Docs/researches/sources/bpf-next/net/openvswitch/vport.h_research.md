# Research: sources/bpf-next/net/openvswitch/vport.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport.h`
- Purpose: declares the vport abstraction, vport ops interface, creation parameters, and upcall stats structures.
- Important symbols: `struct vport`, `struct vport_parms`, `struct vport_ops`, `struct vport_portids`, `struct vport_upcall_stats_percpu`, helpers `vport_priv()`, `vport_from_priv()`, `ovs_vport_ops_register()`.
- Dependencies: includes `datapath.h`, netlink, skb, tunnel, reciprocal division, and stats synchronization headers.
- Integration role: common contract for all OVS port implementations and datapath callers.
- Risks: `vport_priv()` assumes the same alignment convention as `ovs_vport_alloc()`. `struct vport_ops.destroy()` must defer freeing until after RCU grace periods if the port was visible in datapath state.
- Study notes: `owner` in `struct vport_ops` is filled by the `ovs_vport_ops_register()` macro, not by each module manually.
