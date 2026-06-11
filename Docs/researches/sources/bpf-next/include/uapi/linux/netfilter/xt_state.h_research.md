# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_state.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_state.h`
Purpose: legacy state match ABI. Important symbols: state bit macros and `xt_state_info`. Integration role: older `-m state` interface over conntrack state bits; risks/study notes: depends on external `IP_CT_*` constants and is effectively a compatibility layer over conntrack.
