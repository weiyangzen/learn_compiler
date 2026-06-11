# Research: sources/bpf-next/net/netfilter/xt_connlimit.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_connlimit.c`
- Purpose: `connlimit` match limiting concurrent connections per masked source/destination address and conntrack zone.
- Key symbols: `connlimit_mt()`, per-family key construction, backend allocator `nf_conncount_init()`, hotdrop on count failure.
- Dependencies: conntrack, zone extraction, `nf_conncount_count_skb`.
- Integration role: stateful admission-control match for per-host or per-subnet connection caps.
- Risks/study notes: count backend failure sets `par->hotdrop`; IPv6 keys include masked address plus zone id, IPv4 uses masked 32-bit address plus zone id.
