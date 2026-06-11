# Research: sources/bpf-next/net/netfilter/xt_state.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_state.c`
- Purpose: legacy `state` match exposing a subset of conntrack state.
- Key symbols: `state_mt()` maps conntrack presence/status into `XT_STATE_*` bits; `state_mt_check()` acquires conntrack netns refs.
- Dependencies/integration: thin wrapper over `nf_ct_get()` and conntrack state macros.
- Risks/study notes: effectively older/narrower than `xt_conntrack.c`; only checks state bits, not status/address/port metadata.
