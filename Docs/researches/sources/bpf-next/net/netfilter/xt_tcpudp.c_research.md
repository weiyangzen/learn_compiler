# Research: sources/bpf-next/net/netfilter/xt_tcpudp.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_tcpudp.c`
- Purpose: core transport/header matches for `tcp`, `udp`, `udplite`, `icmp`, and `icmp6`.
- Key symbols: `tcp_mt()` checks ports, flags, and optional TCP option presence; `udp_mt()` checks ports; `icmp_match()` / `icmp6_match()` check type/code ranges. Shared helpers include `port_match()`, `tcp_find_option()`, and type/code predicates.
- Dependencies/integration: IPv4/IPv6 checkentry functions validate inversion flags and, for transport protocols, base-rule metadata already constrains `-p`.
- Risks/study notes: TCP fragment handling is intentionally harsh: `fragoff == 1` is hotdropped as suspicious. This file is foundational because many other matches assume transport header access patterns similar to these.
