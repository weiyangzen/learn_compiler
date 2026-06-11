# Research: sources/bpf-next/net/netfilter/xt_set.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_set.c`
- Purpose: xtables bridge to ipset, implementing `set` match revisions 0/1/3/4 and `SET` target revisions 0/1/2/3.
- Key symbols: `match_set()` wraps `ip_set_test()` and inversion; `ADT_OPT(...)` builds `ip_set_adt_opt`; revisioned match/target handlers mostly differ in struct ABI and optional support for return-nomatch, counters, timeouts, and packet metadata mapping.
- Dependencies/integration: deeply tied to ipset kernel API (`ip_set_nfnl_get_byindex`, `ip_set_add/del/test`, command flags). `set_target_v3()` can map set extensions into `skb->mark`, `skb->priority`, or TX queue.
- Risks/study notes: many revisions exist for compatibility, so ABI study matters as much as logic. Hook/table restrictions are only enforced for `--map-set` in rev3 target. Reference acquisition and release for each referenced set index are explicit and easy to audit.
