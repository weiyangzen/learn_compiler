# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_ah.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_ah.c`
Purpose: xtables match for IPv6 Authentication Header parameters.

Important symbols/configuration: `ah_mt6` locates `NEXTHDR_AUTH`, reads `struct ip_auth_hdr`, computes `ipv6_authlen`, and matches SPI range, header length, and reserved-field expectations; `ah_mt6_check` validates inversion flags.

Dependencies: `ipv6_find_hdr`, `skb_header_pointer`, AH layout, xtables match API.

Integration role: lets legacy rules match IPsec AH traffic based on header contents.

Risks: parse failures often set `hotdrop`; matching on reserved bits or exact length is brittle against unexpected packet shapes but deliberate.

Study notes: similar pattern appears in other header-specific matches in this directory.
