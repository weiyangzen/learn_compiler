# Research: sources/bpf-next/net/ipv4/netfilter/ipt_ah.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/ipt_ah.c`
- Purpose: iptables match for IPsec AH SPI ranges.
- Important symbols: `ah_mt()` rejects fragments, safely fetches `struct ip_auth_hdr`, and range-matches `spi` via `spi_match()`; `ah_mt_check()` validates inversion flags; match is pinned to `IPPROTO_AH`.
- Dependencies: xtables match registration, AH header layout, skb header accessor helpers.
- Integration role: optional match extension for legacy iptables rules involving AH traffic.
- Risks: truncated packets set `hotdrop`, so malformed traffic is dropped rather than merely not matching.
- Study notes: extremely focused module with clear protocol-specific matching semantics.
