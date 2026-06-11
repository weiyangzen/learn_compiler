# Research: sources/bpf-next/net/openvswitch/vport-gre.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport-gre.c`
- Purpose: implements the OVS GRE tunnel vport type using a GRETAP fallback device.
- Important symbols: `gre_tnl_create()`, `gre_create()`, `ovs_gre_vport_ops`.
- Dependencies: uses `gretap_fb_dev_create()`, `ovs_netdev_link()`, and vport lifecycle helpers.
- Integration role: supplies GRE L2 tunnel ports to the OVS datapath.
- Risks: much less configurable than VXLAN/Geneve in this file; no custom option parsing is exposed here. Failure handling depends on RTNL-protected device teardown.
- Study notes: like Geneve, this is a thin vport wrapper around an existing kernel tunnel device.
