# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_frag.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_frag.c`
Purpose: xtables match for IPv6 Fragment header fields.

Important symbols/configuration: `frag_mt6` locates `NEXTHDR_FRAGMENT`, reads `struct frag_hdr`, and matches identification range plus flags for reserved bits, first fragment, MF, and non-MF; `frag_mt6_check` validates inversion flags.

Dependencies: IPv6 fragment header parsing via `ipv6_find_hdr`, xtables match API.

Integration role: allows filtering/policy based on IPv6 fragmentation metadata.

Risks: parse errors set `hotdrop`; reserved-bit and offset checks assume exact RFC-compliant encoding and may be used to drop malformed traffic.

Study notes: straightforward field matcher; useful to compare with `ip6t_ipv6header.c`, which only detects presence of fragment headers.
