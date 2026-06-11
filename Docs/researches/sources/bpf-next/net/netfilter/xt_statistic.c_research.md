# Research: sources/bpf-next/net/netfilter/xt_statistic.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_statistic.c`
- Purpose: `statistic` match supporting random probability and every-Nth packet selection.
- Key symbols: `xt_statistic_priv` stores an atomic counter; `statistic_mt()` uses `get_random_u32()` in random mode and atomic compare/exchange in nth mode.
- Dependencies/integration: per-rule private state allocated in `statistic_mt_check()`, hidden from userspace with `usersize`.
- Risks/study notes: nth mode mutates shared global rule state, so matches are cross-CPU/global rather than flow-local.
