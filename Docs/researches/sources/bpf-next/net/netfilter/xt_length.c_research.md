# Research: sources/bpf-next/net/netfilter/xt_length.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_length.c`
- Purpose: `length` match for packet size ranges.
- Key symbols: IPv4 uses `skb_ip_totlen(skb)` in `length_mt()`, IPv6 uses raw `skb->len` in `length_mt6()`.
- Dependencies/integration: one simple match per family using `xt_length_info`.
- Risks/study notes: IPv4 and IPv6 length sources differ, so semantics are not perfectly symmetric.
