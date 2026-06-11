# Research: sources/bpf-next/include/net/tc_act/tc_mpls.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_mpls.h`
Purpose: tc MPLS action state and RCU-safe readers for MPLS mutation parameters. Important symbols: `struct tcf_mpls_params`, action selectors, label/tc/ttl/bos/proto fields, sentinel constants `ACT_MPLS_*_NOT_SET`, and accessors `tcf_mpls_*()`. Dependencies/integration: depends on tc action core and UAPI MPLS action definitions. Risks/study notes: all getters do independent RCU reads, so multi-field consistency is not guaranteed unless caller holds stronger synchronization.
