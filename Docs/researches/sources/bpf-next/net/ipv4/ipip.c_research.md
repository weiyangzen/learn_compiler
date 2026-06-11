# Research: sources/bpf-next/net/ipv4/ipip.c

Source group: `group-004066-f532e8c28a43`
Grouped report: `Docs/researches/groups/group-004066-f532e8c28a43_research.md`

## `sources/bpf-next/net/ipv4/ipip.c`
- Purpose: IPv4-in-IPv4 tunnel driver, with optional MPLS-over-IPv4 receive/transmit support. It layers a concrete tunnel driver on top of the generic `ip_tunnel` library.
- Important symbols: `ipip_tunnel_rcv()` finds the matching tunnel, checks policy, strips the outer header, optionally creates metadata dst for collect-metadata mode, and hands off to `ip_tunnel_rcv()`; `ipip_tunnel_xmit()` selects IPIP vs MPLS payload protocol, prepares offloads, and delegates to `ip_md_tunnel_xmit()` or `ip_tunnel_xmit()`; `ipip_err()` maps ICMP errors back into per-tunnel PMTU/redirect/error counters; `ipip_tunnel_ctl()` validates ioctl-provided protocol/header fields; rtnl handlers `ipip_newlink()` / `ipip_changelink()` map netlink attrs into tunnel parameters.
- Dependencies/configuration: depends on `ip_tunnel.c`/`ip_tunnel_core.c`, XFRM tunnel registration for receive dispatch, metadata dst support, optional MPLS support under `CONFIG_MPLS`, and netlink attributes including encapsulation and collect-metadata knobs.
- Integration role: this is the canonical simple L3 tunnel implementation using the common tunnel substrate. It provides both fixed-endpoint devices and metadata-driven variants and exposes them via rtnetlink as `"ipip"` and fallback `"tunl0"`.
- Risks: receive matching plus optional `protocol` filtering can silently reject packets; collect-metadata mode changes both lookup and transmit cache semantics; ICMP handling only has limited fidelity because outer ICMP payload is truncated in practice; `ipip_changelink()` rejects collect-metadata changes and enforces point-to-point flag consistency.
- Study notes: compare this driver’s minimal protocol-specific code with the generic helpers in `ip_tunnel.c`; the `ipproto` selection and `skb_set_inner_ipproto()` path are key to offload correctness; `ipip_fill_forward_path()` is notable because it feeds generic forward-path reporting instead of the dataplane.
