# Research: sources/bpf-next/net/openvswitch/vport-geneve.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport-geneve.c`
- Purpose: implements the OVS Geneve tunnel vport type.
- Important symbols: `geneve_tnl_create()`, `geneve_get_options()`, `ovs_geneve_vport_ops`, module init/exit registration.
- Dependencies: uses `geneve_dev_create_fb()`, `ovs_vport_alloc()`, `ovs_netdev_link()`, and tunnel option nlattrs (`OVS_TUNNEL_ATTR_DST_PORT`).
- Integration role: provides an OVS-managed netdevice-backed Geneve port in collect-metadata mode via the shared vport framework.
- Risks: creation requires a userspace-supplied destination port and tears down via `rtnl_delete_link()` on failure. The private `geneve_port` only stores dst port; all other tunnel behavior comes from the underlying Geneve device.
- Study notes: this module is mostly a thin adapter from OVS vport lifecycle to kernel Geneve device lifecycle.
