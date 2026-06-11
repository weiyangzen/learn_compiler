# Research: sources/bpf-next/net/ipv4/ip_vti.c

Source group: `group-004066-f532e8c28a43`
Grouped report: `Docs/researches/groups/group-004066-f532e8c28a43_research.md`

## `sources/bpf-next/net/ipv4/ip_vti.c`
- Purpose: VTI (Virtual Tunnel Interface) implementation for IPv4-over-IPsec style tunneling. It binds tunnel netdevices to XFRM state/policy processing instead of performing ordinary outer-IP encapsulation itself.
- Important symbols: `vti_input()/vti_rcv()/vti_rcv_cb()` receive ESP/AH/IPComp/IPIP-protected traffic, map it to a VTI device via `ip_tunnel_lookup()`, then delegate to XFRM input and policy checks; `vti_xmit()` resolves routes/XFRM state and transmits via `dst_output()` with tunnel keys carried in `flowi_mark`; `vti4_err()` maps ICMP errors back into XFRM PMTU/redirect updates; `vti_tunnel_ctl()` constrains ioctl configuration and forces VTI flag semantics.
- Dependencies/configuration: depends heavily on XFRM protocol registration (`xfrm4_protocol_register`, optional `xfrm4_tunnel_register`), `XFRM_TUNNEL_SKB_CB`/`XFRM_SPI_SKB_CB` side channels, generic tunnel helpers from `ip_tunnel.*`, and rtnetlink per-net setup. Optional IPIP tunnel handler registration is gated by `CONFIG_INET_XFRM_TUNNEL`, with IPv6 variant under `CONFIG_IPV6`.
- Integration role: this is a specialized tunnel driver layered on `ip_tunnel` infrastructure but semantically coupled to IPsec policy/state. It provides the device-facing abstraction for routing traffic into/out of XFRM tunnel mode with keyed marks.
- Risks: transmit behavior depends on correct XFRM state lookup and `mark` handling; receive path temporarily overwrites `skb->mark` for policy validation; protocol callbacks are split across handler/input/cb/error stages, so wrong registration ordering would be hard to debug; control-plane validation is intentionally narrow and GRE-key compatibility is repurposed for VTI keys.
- Study notes: compare VTI transmit with `ipip` transmit to see the difference between true IP encapsulation and XFRM-routed forwarding; follow how `parms.i_key/o_key` become packet marks; inspect `vti_rcv_cb()` carefully because it is where the final tunnel device/accounting decision happens after XFRM processing.
