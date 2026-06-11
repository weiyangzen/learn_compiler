# Research: sources/bpf-next/tools/lib/subcmd/sigchain.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/sigchain.c`
Purpose: small signal-handler stacking utility. Important symbols: static `signals[]` array, `sigchain_push()`, `sigchain_pop()`, and `sigchain_push_common()` for the standard termination set. Dependencies/integration: used by pager cleanup so signal delivery first waits for pager shutdown then re-raises. Risks/study notes: only `sigchain_pop()` and `sigchain_push_common()` are public; storage is fixed to signals `< 32`, enforced by `check_signum()`.
