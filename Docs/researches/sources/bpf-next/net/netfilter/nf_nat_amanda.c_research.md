# Research: sources/bpf-next/net/netfilter/nf_nat_amanda.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_amanda.c`
- Purpose: NAT helper for Amanda control traffic that rewrites advertised TCP ports carried inside UDP payloads.
- Important symbols: `nat_helper_amanda`, `help()`, module init/exit with `nf_nat_amanda_hook`.
- Dependencies: conntrack helper/expectation APIs, NAT helper APIs, UDP packet mangling via `nf_nat_mangle_udp_packet()`, Amanda conntrack hook definition.
- Integration role: protocol-specific helper that reserves/rewrites related-data ports so follow-on Amanda connections match the NATed control flow.
- Risks: drops if no port is available or payload mangling fails; assumes helper hook singleton via `BUG_ON(nf_nat_amanda_hook != NULL)`.
- Study notes: helper pattern is `save original port -> allocate replacement -> rewrite payload -> set expectation to follow master`.
