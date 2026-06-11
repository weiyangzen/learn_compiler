# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_hbh.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_hbh.c`
Purpose: xtables matches for Hop-by-Hop (`hbh`) and Destination (`dst`) options headers.

Important symbols/configuration: common matcher `hbh_mt6` locates either `NEXTHDR_HOP` or `NEXTHDR_DEST` depending on which registration invoked it, checks overall header length, and optionally enforces an ordered list of option type/length pairs from `struct ip6t_opts`; `hbh_mt6_check` rejects unknown inversion flags and explicitly does not implement non-strict matching.

Dependencies: IPv6 extension-header helpers, xtables options ABI, two match registrations sharing one implementation.

Integration role: fine-grained filtering on IPv6 options headers for legacy ip6tables.

Risks: only strict option ordering is supported; malformed or truncated options can lead to false negatives or `hotdrop`; the implementation assumes linear stepping through TLVs and does not expose a more flexible “contains option anywhere” mode.

Study notes: note the alias `ip6t_dst` and the comment that match order in `hbh_mt6_reg` matters for choosing hop-by-hop vs destination header matching.
