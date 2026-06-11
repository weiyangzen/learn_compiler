# Research: sources/bpf-next/net/netfilter/xt_realm.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_realm.c`
- Purpose: IPv4 `realm` match against routing realm (`dst->tclassid`) masked value.
- Key symbols: `realm_mt()` compares `info->id` with `dst->tclassid & info->mask`, plus inversion.
- Dependencies/integration: routing-destination metadata via `skb_dst(skb)`; IPv4-only registration with restricted hooks.
- Risks/study notes: no `checkentry`; assumes `skb_dst()` is valid in supported hooks.
