# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_rateest.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_rateest.h`
Purpose: rate-estimator match ABI. Important symbols: match flags/modes and `xt_rateest_match_info` with two estimator names, thresholds, and opaque pointers. Integration role: compares absolute or relative measured rates from named estimators; risks/study notes: flag combinations determine which fields (`bps*`,`pps*`) are interpreted.
