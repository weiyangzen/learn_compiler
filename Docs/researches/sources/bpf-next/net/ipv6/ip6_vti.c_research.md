# Research: sources/bpf-next/net/ipv6/ip6_vti.c

Source group: `group-004079-38d75cfefc6e`
Grouped report: `Docs/researches/groups/group-004079-38d75cfefc6e_research.md`

## `sources/bpf-next/net/ipv6/ip6_vti.c`
- Purpose: IPv6 VTI (`vti6`) device implementation for policy/IPsec tunneling. Unlike generic `ip6tnl`, transmit/receive is tightly coupled to XFRM state lookup and mark/key-based policy selection.
- Important symbols:
  - Per-net registry mirrors `ip6tnl`: `struct vti6_net`, `vti6_tnl_lookup`, `vti6_tnl_link`, `vti6_locate`.
  - Rx path: `vti6_input_proto` locates the tunnel, validates tunnel proto/policy, stores the tunnel in `XFRM_TUNNEL_SKB_CB`, and enters `xfrm_input`; `vti6_rcv_cb` finishes by enforcing inbound policy with the tunnel input key as mark and accounting to the device.
  - Tx path: `vti6_tnl_xmit` decodes session flow, overwrites `flowi_mark` with tunnel output key, then `vti6_xmit` performs route/XFRM lookup and sends via `dst_output`.
  - Error handling is IPsec-aware: `vti6_err` parses ESP/AH/IPComp SPI and updates PMTU or redirects the matching XFRM state.
  - Netlink/ioctl management uses VTI-specific parameter structs with inbound/outbound keys.
- Dependencies/integration:
  - Deeply integrated with XFRM protocols/tunnels (`ESP`, `AH`, `COMP`, optionally IPv6 xfrm tunnel receive handlers), `ip6_tnl_rcv_ctl` / `ip6_tnl_xmit_ctl`, and tunnel netdevice plumbing.
- Risks:
  - Correct behavior depends on mark/key propagation and XFRM state matching; a wrong mark or wrong family/mode check can silently blackhole traffic.
  - MTU handling is delegated to post-XFRM route state; PTB generation differs for IPv4 vs IPv6 inner packets.
- Study notes: compare this file against `ip6_tunnel.c`; the control-plane shape is similar, but the datapath is XFRM-first rather than generic encapsulation-first.
