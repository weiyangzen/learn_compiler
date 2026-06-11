# Research: sources/bpf-next/include/net/tc_act/tc_connmark.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_connmark.h`
Purpose: tc action state for copying/using conntrack mark information. Important symbols: `struct tcf_connmark_parms`, `zone`, `action`, `struct tcf_connmark_info`, `parms`, `to_connmark()`. Dependencies/integration: depends on tc action core plus `struct net`; the actual conntrack interaction is elsewhere. Risks/study notes: parameter block is RCU-managed, so updates must preserve readers; zone scoping is the main config dimension visible here.
