# Research: sources/bpf-next/net/netfilter/xt_quota.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_quota.c`
- Purpose: `quota` match that decrements a byte quota until exhausted.
- Key symbols: `xt_quota_priv` holds mutable `quota` under `spinlock_t`; `quota_mt()` subtracts `skb->len` when possible and otherwise clamps quota to zero forever.
- Dependencies/integration: per-rule private state is allocated in `quota_mt_check()` and hidden from userspace via `usersize`.
- Risks/study notes: quota is global per rule, not per source/destination; once under quota threshold, even tiny packets stop matching because the counter is forced to zero.
