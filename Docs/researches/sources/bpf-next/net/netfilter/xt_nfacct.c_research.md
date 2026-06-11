# Research: sources/bpf-next/net/netfilter/xt_nfacct.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_nfacct.c`
- Purpose: `nfacct` match that updates an nfnetlink accounting object and returns whether it is over quota.
- Key symbols: `nfacct_mt()` calls `nfnl_acct_update()` then `nfnl_acct_overquota()`; `nfacct_mt_checkentry()` resolves the named accounting object and stores the kernel pointer.
- Dependencies/integration: tied to nfnetlink accounting infrastructure; two registered revisions with different struct sizes/usersizes.
- Risks/study notes: runtime side effect happens even when the match result is false, because counters are updated before quota check.
