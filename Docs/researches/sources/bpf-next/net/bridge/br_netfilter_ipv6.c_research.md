# Research: sources/bpf-next/net/bridge/br_netfilter_ipv6.c

Source group: `group-004039-c688d41d812b`
Grouped report: `Docs/researches/groups/group-004039-c688d41d812b_research.md`

## `sources/bpf-next/net/bridge/br_netfilter_ipv6.c`
- Purpose: IPv6-specific half of bridge netfilter pre-routing. It validates IPv6 packets, records original destination, runs PF_INET6 PRE_ROUTING, then restores bridge forwarding/routing behavior analogously to the IPv4 path in `br_netfilter_hooks.c`.
- Important symbols/config:
  - `br_validate_ipv6()`: trims/validates the IPv6 packet, checks version, payload length, optional hop-by-hop length, and clears `IP6CB`.
  - `br_nf_pre_routing_ipv6()`: allocates `nf_bridge_info`, calls `setup_pre_routing()`, stores `nf_bridge->ipv6_daddr`, and enters `NF_INET_PRE_ROUTING`.
  - `br_nf_pre_routing_finish_ipv6()`: resolves post-netfilter destination using `ip6_route_input()`, decides whether the frame remains bridge-forwarded or becomes routed/local, then resumes PF_BRIDGE processing.
  - `br_nf_ipv6_daddr_was_changed()`: DNAT detector via stored original destination comparison.
- Dependencies visible here:
  - Uses helpers defined in `br_netfilter_hooks.c`: `setup_pre_routing()`, `nf_bridge_update_protocol()`, `br_nf_hook_thresh()`, `br_nf_pre_routing_finish_bridge()`.
  - Relies on IPv6 stack route/input helpers and bridge parent route fallback `bridge_parent_rtable()`.
- Integration role:
  - This file is not standalone bridge logic; it is the IPv6 branch selected by `br_nf_pre_routing()` in `br_netfilter_hooks.c`.
  - It keeps the IPv6-specific validation and route-resolution details out of the shared hook file.
- Risks/hot spots:
  - `br_validate_ipv6()` is the gatekeeper before sending bridged data into PF_INET6; bad trimming/length handling would destabilize later hook consumers.
  - The finish path assumes route state is meaningful after `ip6_route_input()` and uses `skb_dst(skb)->dev == dev` as the bridge-vs-route discriminator, mirroring the delicate IPv4 logic.
- Study notes:
  - Read this as the IPv6 specialization of the PRE_ROUTING detour only; forward/postrouting remain in `br_netfilter_hooks.c`.
  - Compare this file directly with `br_nf_pre_routing_finish()` in the IPv4 path to understand the shared algorithm and the IPv6-only differences.
