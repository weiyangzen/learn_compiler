# Research: sources/bpf-next/net/ipv4/ip_tunnel_core.c

Source group: `group-004066-f532e8c28a43`
Grouped report: `Docs/researches/groups/group-004066-f532e8c28a43_research.md`

## `sources/bpf-next/net/ipv4/ip_tunnel_core.c`
- Purpose: shared tunnel-core utilities used across IPv4/IPv6 tunnel implementations. It handles outer-header transmit, generic decap header pulling/offload prep, PMTU-generated ICMP construction for bridged tunnels, tunnel metadata reply cloning, and lightweight-tunnel (lwt) netlink state parsing/serialization.
- Important symbols: `iptunnel_xmit()` pushes an outer IPv4 header and calls `ip_local_out()` while enforcing recursion limits; `__iptunnel_pull_header()` strips outer tunnel headers and normalizes skb protocol/offload state; `skb_tunnel_check_pmtu()` plus `iptunnel_pmtud_build_icmp*()` generate ICMP/ICMPv6 PTB responses when encapsulation itself must signal PMTU; `ip_tun_build_state()` / `ip6_tun_build_state()` parse lwtunnel netlink attributes into `struct ip_tunnel_info`; `ip_tunnel_parse_protocol()` backs `ip_tunnel_header_ops`.
- Dependencies/configuration: tied to `lwtunnel_state`, netlink attribute policy parsing, dst cache in lwt state, tunnel metadata option formats for Geneve/VXLAN/ERSPAN, IPv6 helpers when enabled, and generic skb offload helpers. Exported `iptun_encaps`/`ip6tun_encaps` arrays are global registration points for encapsulation providers.
- Integration role: concrete tunnel drivers call these helpers instead of open-coding common skb/header work. Route-based lightweight tunnels use the lwt state builders here, and metadata-based tunnels depend on the option parsing/serialization logic.
- Risks: PMTU reply builders mutate the original skb in place and assume an L2 header is present; lwt option parsing enforces mutually exclusive option families and strict length/alignment rules that are easy to break; `iptunnel_handle_offloads()` deliberately toggles `encapsulation` and checksum state in ways drivers must respect.
- Study notes: read `iptunnel_xmit()` alongside callers in `ip_tunnel.c`; inspect how Geneve/VXLAN/ERSPAN options are encoded into `ip_tunnel_info->options_len`; the `BUILD_BUG_ON(IP_TUNNEL_OPTS_MAX != 255)` signals ABI sensitivity around option sizing.
