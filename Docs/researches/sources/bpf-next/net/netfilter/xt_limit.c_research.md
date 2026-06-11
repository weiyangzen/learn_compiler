# Research: sources/bpf-next/net/netfilter/xt_limit.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_limit.c`
- Purpose: global token-bucket rate limiter (`limit`) shared across all packets hitting a rule.
- Key symbols: `xt_limit_priv` stores mutable `prev` and `credit`; `limit_mt()` updates credits locklessly with `xchg` and `cmpxchg`; `user2credits()` converts userspace rate scale to internal credits.
- Dependencies/integration: `limit_mt_check()` allocates shared per-rule state and stores it through `r->master`; compat translation helpers preserve 32-bit userspace ABI.
- Risks/study notes: this is SMP-aware but intentionally single-state per rule, not per-flow; the lockless update loop is subtle and worth close reading. `usersize = offsetof(..., prev)` keeps kernel-only state out of userspace ABI.
