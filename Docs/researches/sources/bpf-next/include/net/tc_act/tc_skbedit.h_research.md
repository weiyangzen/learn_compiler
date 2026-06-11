# Research: sources/bpf-next/include/net/tc_act/tc_skbedit.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_skbedit.h`
Purpose: tc action state for editing skb metadata such as mark, priority, ptype, queue mapping, and DS field inheritance. Important symbols: `tcf_skbedit_params`, flag-based predicates `is_tcf_skbedit_*`, accessors for mark/ptype/priority/queue, and ingress-vs-egress queue mapping tests. Dependencies/integration: depends on tc action core and UAPI flags like `SKBEDIT_F_*`; parameters are RCU-replaced. Risks/study notes: `is_tcf_skbedit_with_flag()` checks equality, not bit inclusion, so composite flag usage needs careful reading in implementation.
