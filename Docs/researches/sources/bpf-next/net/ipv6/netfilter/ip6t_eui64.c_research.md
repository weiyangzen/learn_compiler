# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_eui64.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_eui64.c`
Purpose: xtables match that checks whether an IPv6 source interface identifier matches the sender MAC-derived EUI-64.

Important symbols/configuration: `eui64_mt6` only supports Ethernet devices, requires a valid MAC header, reconstructs expected EUI-64 from `eth_hdr(skb)->h_source`, flips the U/L bit, inserts `ff:fe`, then compares with the low 64 bits of IPv6 source address.

Dependencies: Ethernet header helpers, IPv6 header access, xtables match API.

Integration role: niche policy match for environments expecting SLAAC/EUI-64-derived addresses to align with L2 identity.

Risks: only meaningful on non-privacy, EUI-64-style addressing; sets `hotdrop` if MAC header state is invalid; will not match many modern IPv6 deployments using stable-privacy or temporary addresses.

Study notes: compact, self-contained, and intentionally narrow in scope.
