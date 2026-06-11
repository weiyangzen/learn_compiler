# Research: sources/bpf-next/net/openvswitch/vport-internal_dev.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport-internal_dev.c`
- Purpose: implements OVS internal ports as synthetic netdevices.
- Important symbols: `internal_dev_xmit()`, `internal_dev_recv()`, `internal_dev_create/destroy()`, `ovs_is_internal_dev()`, `ovs_internal_dev_get_vport()`, `ovs_internal_dev_rtnl_link_register()`.
- Dependencies: uses `vport-netdev.h`, `datapath.h`, rtnetlink, ethtool, and Ethernet helpers.
- Integration role: this is the local datapath-facing netdevice type, including the special local port (`OVSP_LOCAL`).
- Risks: TX path re-injects packets into OVS via `ovs_vport_receive()`, so skb ownership and stats ordering matter. RX path forcibly resets dst/conntrack state before delivering into the host stack. Promiscuity is manually managed.
- Study notes: `do_setup()` sets `IFF_OPENVSWITCH`, `IFF_NO_QUEUE`, software offload features, and random MAC; `priv_destructor` is intentionally delayed until after successful registration.
