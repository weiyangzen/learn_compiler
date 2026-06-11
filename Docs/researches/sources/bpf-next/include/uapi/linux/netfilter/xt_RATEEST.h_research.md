# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_RATEEST.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_RATEEST.h`
Purpose: target payload for creating/updating named rate estimators. Important symbol: `struct xt_rateest_target_info` with interface-sized name, interval, ewma log, opaque pointer. Integration role: kernel rate estimators can then be referenced by matches; risks/study notes: estimator object identity is name-based.
