# Research: sources/bpf-next/net/ipv6/ip6_offload.h

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ip6_offload.h`
- Purpose: small internal header declaring IPv6 offload init/exit hooks used by `ip6_offload.c`.
- Important symbols: `ipv6_exthdrs_offload_init()`, `udpv6_offload_init()/exit()`, `tcpv6_offload_init()`.
- Dependencies/config: header-only; consumers must supply the actual protocol offload implementations.
- Integration role: compilation boundary for IPv6 offload registration code and the protocol-specific offload units it wires together.
- Risks: no guards beyond the include guard; notably only UDP has an `exit` declaration here, while `ip6_offload.c` only uses init paths in the shown code.
- Study notes: this file matters mainly as a map of what offload subcomponents exist in this subtree.
