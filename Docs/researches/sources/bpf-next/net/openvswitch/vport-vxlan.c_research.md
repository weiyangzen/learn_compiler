# Research: sources/bpf-next/net/openvswitch/vport-vxlan.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport-vxlan.c`
- Purpose: implements the OVS VXLAN tunnel vport type, including optional VXLAN GBP extension support.
- Important symbols: `vxlan_tnl_create()`, `vxlan_get_options()`, `vxlan_configure_exts()`, `ovs_vxlan_netdev_vport_ops`.
- Dependencies: uses kernel VXLAN support (`vxlan_dev_create()`), OVS tunnel nlattrs (`OVS_TUNNEL_ATTR_DST_PORT`, `OVS_TUNNEL_ATTR_EXTENSION`), and common vport-netdev helpers.
- Integration role: provides VXLAN tunnel ports in collect-metadata mode to the OVS datapath.
- Risks: requires userspace-supplied dst port; extension parsing only recognizes `OVS_VXLAN_EXT_GBP`. Configuration uses `VXLAN_F_COLLECT_METADATA` and `VXLAN_F_UDP_ZERO_CSUM6_RX`; behavior is largely delegated to the kernel VXLAN device.
- Study notes: unlike Geneve, this file parses a nested extension block and reflects it back through `get_options()`.
