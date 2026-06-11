# Research: sources/bpf-next/net/netfilter/xt_mark.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_mark.c`
- Purpose: packet mark support: `MARK` target updates `skb->mark`; `mark` match tests it.
- Key symbols: `mark_tg()` computes `(old & ~mask) ^ mark`; `mark_mt()` matches masked equality with invert. Target is revision 2 only.
- Dependencies/integration: target is exposed for IPv4, optionally ARP, and optionally IPv6; match is `NFPROTO_UNSPEC`.
- Risks/study notes: simple but ABI-relevant because target/match names differ by case and aliasing; ARP support is compile-time conditional.
