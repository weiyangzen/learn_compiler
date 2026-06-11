# Research: sources/bpf-next/net/netfilter/xt_connmark.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_connmark.c`
- Purpose: Xtables `CONNMARK` target plus `connmark` match. It copies/updates marks between `skb->mark` and conntrack `ct->mark`, with optional bit shifting in revision 2.
- Key symbols: `connmark_tg_shift()` implements `XT_CONNMARK_SET`, `SAVE`, `RESTORE`; `connmark_mt()` matches `ct->mark & mask`; `connmark_tg_reg[]` exposes IPv4/IPv6 rev1/rev2 targets; `connmark_mt_reg` exposes the match.
- Dependencies/integration: relies on conntrack lookup via `nf_ct_get()`, netns refcounting via `nf_ct_netns_get/put()`, and event propagation via `nf_conntrack_event_cache(IPCT_MARK, ct)`.
- Risks/study notes: no effect without an attached conntrack entry; mark updates use `READ_ONCE/WRITE_ONCE` but no explicit locking, so this is optimized for atomic field replacement rather than compound coordination; rev1 target is just a compatibility wrapper into rev2-without-shift behavior.
