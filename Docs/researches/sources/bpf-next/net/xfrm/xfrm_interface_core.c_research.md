# Research: sources/bpf-next/net/xfrm/xfrm_interface_core.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_interface_core.c`
- Purpose: implements the `xfrm` virtual netdevice, its rtnetlink/lwtunnel control plane, and IPv4/IPv6 protocol hooks that route IPsec traffic through per-`if_id` interfaces.
- Important symbols: per-net registry `struct xfrmi_net`; interface lookup/linking (`xfrmi_hash`, `xfrmi_lookup`, `xfrmi_link`, `xfrmi_unlink`, `xfrmi_locate`); TX/RX path (`xfrmi_xmit`, `xfrmi_xmit2`, `xfrmi_rcv_cb`, `xfrmi_input`); link ops `xfrmi_link_ops`; protocol registrations `xfrmi_*_protocol`; init/fini `xfrmi_init`/`xfrmi_fini`.
- Dependencies: depends on netdevice, rtnetlink, lwtunnel, XFRM protocol registration APIs, metadata dst, routing, policy check, and optionally BPF helper registration.
- Integration role: maps XFRM state `if_id` to a virtual interface, enabling route-based IPsec and collect-metadata workflows; also provides lwtunnel encapsulation state carrying `if_id`/`link`.
- Risks: many moving pieces combine: per-net hashes, RCU lookup, metadata mode versus fixed `if_id`, recursive routing loop detection, PMTU/ICMP handling, and dual-stack protocol registration. `collect_md` is mutually exclusive with explicit `link/if_id`.
- Study notes: `xfrmi_rcv_cb` is the receive-side interface binding point after XFRM decap; `xfrmi_xmit2` is the transmit-side lookup that re-enters `xfrm_lookup_with_ifid`.
