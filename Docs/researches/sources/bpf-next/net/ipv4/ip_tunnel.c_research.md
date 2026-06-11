# Research: sources/bpf-next/net/ipv4/ip_tunnel.c

Source group: `group-004066-f532e8c28a43`
Grouped report: `Docs/researches/groups/group-004066-f532e8c28a43_research.md`

## `sources/bpf-next/net/ipv4/ip_tunnel.c`
- Purpose: common IPv4 tunnel device library. It provides tunnel lookup/registration, netdevice lifecycle, generic receive/transmit helpers, PMTU/error handling, netlink/ioctl-facing control, and encapsulation-op registration.
- Important symbols: `ip_tunnel_lookup()` implements the multi-stage matching policy across exact/local/remote/key/fallback/collect-md tunnels; `ip_tunnel_create()/ip_tunnel_update()/ip_tunnel_ctl()` manage device creation and mutation; `ip_tunnel_rcv()` decapsulates and hands packets to GRO cells; `ip_tunnel_xmit()` and `ip_md_tunnel_xmit()` build outer routing/TTL/TOS/DF handling for configured vs metadata-driven tunnels; `ip_tunnel_encap_*()` manages pluggable extra encapsulation headers.
- Dependencies/configuration: depends on `struct ip_tunnel` and `ip_tunnel_net` from `net/ip_tunnels.h`, rtnetlink/per-net registration, dst cache, GRO cells, XFRM/policy checks, IPv6 helpers for mixed-family PMTU logic, encapsulation ops table `iptun_encaps`, and metadata dst/tunnel-info facilities.
- Integration role: this is the reusable substrate for concrete tunnel drivers such as IPIP/VTI and likely GRE-like users in adjacent files. Driver-specific files mainly set policies/protocols and then delegate most data/control-path mechanics here.
- Risks: lookup precedence is subtle and affects which tunnel receives traffic; PMTU logic mixes inner/outer protocol rules and metadata-vs-configured headers; cache use differs for connected, NBMA, and collect-metadata modes; lifecycle ordering around `collect_md_tun`, fallback device, and hash list removal is RCU-sensitive.
- Study notes: understand the bucket selection and key-match rules first, then compare `ip_tunnel_xmit()` with `ip_md_tunnel_xmit()`; track when `dst_cache` is used versus bypassed; note that `ip_tunnel_bind_dev()` heuristically derives MTU/headroom from current routing, so control-plane changes can affect runtime sizing.
