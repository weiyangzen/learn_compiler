# Research: sources/bpf-next/net/netfilter/nfnetlink_acct.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nfnetlink_acct.c`
Implements named accounting objects exposed over nfnetlink. `struct nf_acct` stores packet/byte counters, optional quota state in trailing `data[]`, and refcounted RCU list membership; handlers create/update/delete/query entries, dump them with optional flag filters, and export helpers like `nfnl_acct_find_get()`, `nfnl_acct_update()`, and `nfnl_acct_overquota()`. Integration is through `NFNL_SUBSYS_ACCT`, per-net lists, and broadcast of `NFACCT_OVERQUOTA`; risks/study notes: delete only succeeds when `refcnt` is exactly one, `GET_CTRZERO` resets counters and overquota state, and quota flags are tightly validated.
