# Research: sources/bpf-next/include/net/tc_act/tc_skbmod.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_skbmod.h`
Purpose: tc action state for low-level skb/L2 modifications. Important symbols: `tcf_skbmod_params`, `flags`, `eth_dst`, `eth_src`, `eth_type`, `action`, and `to_skbmod()`. Dependencies/integration: tc action core plus UAPI skbmod definitions. Risks/study notes: the 64-bit `flags` field suggests extensible operation combinations; actual supported combinations must be checked in implementation.
