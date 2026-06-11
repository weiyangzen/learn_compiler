# Research: sources/bpf-next/include/linux/netfilter/nfnetlink_acct.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nfnetlink_acct.h`
- Purpose: accounting object lookup/update API for nfnetlink accounting.
- Key symbols: quota state enum values, opaque `nf_acct`, `nfnl_acct_find_get()`, `nfnl_acct_put()`, `nfnl_acct_update()`, `nfnl_acct_overquota()`.
- Dependencies/integration: intended for packet path users that attach/update named accounting objects per netns.
- Risks/study notes: refcounted object lifecycle is explicit through find/get and put.
