# Research: sources/bpf-next/net/bridge/netfilter/ebt_ip6.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_ip6.c`
Purpose: legacy ebtables IPv6 match for traffic class, source/destination masked IPv6 addresses, next-header protocol, ports, and ICMPv6 type/code ranges.

Important symbols/configuration: `ebt_ip6_mt()` parses `ipv6hdr`, uses `ipv6_skip_exthdr()` to locate the transport header, and applies protocol-specific comparisons; `ebt_ip6_mt_check()` mirrors IPv4 validation for legal protocol/range combinations.

Dependencies and integration: xtables bridge match `"ip6"`; depends on IPv6 helper APIs and UAPI `ebt_ip6.h`.

Risks: IPv6 extension-header traversal is more complex than IPv4, so parser behavior for uncommon extension stacks matters; rule correctness again depends on check-time protocol constraints.

Study notes: unlike IPv4, there is no explicit fragment-offset rejection in the same form; the code delegates header traversal to `ipv6_skip_exthdr()`.
