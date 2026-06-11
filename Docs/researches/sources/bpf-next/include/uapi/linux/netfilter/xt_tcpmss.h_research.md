# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_tcpmss.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_tcpmss.h`
Purpose: TCP MSS match payload. Important symbol: `xt_tcpmss_match_info { mss_min, mss_max, invert; }`. Integration role: filters SYN packets by advertised MSS range; risks/study notes: independent from the target-side `xt_TCPMSS.h`.
