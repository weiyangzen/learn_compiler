# Research: sources/bpf-next/include/net/tc_act/tc_gact.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_gact.h`
Purpose: generic tc action classification helpers, especially for common verdict actions. Important symbols: `struct tcf_gact`, `__is_tcf_gact_act()`, predicates like `is_tcf_gact_ok()/shot()/trap()/goto_chain()/continue()/reclassify()/pipe()`, and `tcf_gact_goto_chain_index()`. Dependencies/integration: uses tc action core and UAPI `tc_gact` constants; helpers are guarded by `CONFIG_NET_CLS_ACT`. Risks/study notes: this header is primarily dispatch sugar, but `TC_ACT_EXT_CMP`/extended action encoding for goto-chain is important when tracing classifier control flow.
