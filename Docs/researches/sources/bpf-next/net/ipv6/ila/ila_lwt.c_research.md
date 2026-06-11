# Research: sources/bpf-next/net/ipv6/ila/ila_lwt.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/ila/ila_lwt.c`
- Purpose: lwtunnel integration for ILA, letting routes apply locator translation on output or input.
- Important symbols: `struct ila_lwt` adds `dst_cache`, connection state, and hook direction; `ila_output()` rewrites destination and optionally resolves/caches a post-translation route; `ila_input()` handles input-hook translation; `ila_build_state()` parses netlink attributes into `lwtunnel_state`; `ila_encap_ops` registers the lwtunnel backend.
- Dependencies: lwtunnel API, IPv6 routing/XFRM lookup, dst cache, ILA checksum/rewrite helpers, netlink attribute parsing, `fib6_config` for route destination context.
- Integration role: connects ILA’s address-rewrite semantics to route-based forwarding hooks rather than only a standalone translation table.
- Risks: route caching must avoid lwtstate reference loops; build-state validation depends on destination prefix length and identifier format/type; output and input hook modes invert the `sir2ila` translation direction.
- Study notes: `ila_build_state()` is the policy gate, while `ila_output()` is the packet path. Read them together to understand what configurations are actually allowed.
