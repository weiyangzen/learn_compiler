# Research: sources/bpf-next/net/netfilter/xt_CONNSECMARK.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_CONNSECMARK.c`
- Purpose: `CONNSECMARK` target synchronizing SELinux/security marks between skb and conntrack entry.
- Key symbols: `secmark_save()`, `secmark_restore()`, `connsecmark_tg()`, conntrack namespace get/put in check/destroy.
- Dependencies: conntrack presence (`nf_ct_get`), ecache notifications (`IPCT_SECMARK`), tables limited to `mangle` or `security`.
- Integration role: bridges per-packet `skb->secmark` and per-connection `ct->secmark` so later packets/rules can reuse policy state.
- Risks/study notes: SAVE only copies when packet has a mark and connection does not; RESTORE only fills unmarked packets, so order relative to `SECMARK` matters.
