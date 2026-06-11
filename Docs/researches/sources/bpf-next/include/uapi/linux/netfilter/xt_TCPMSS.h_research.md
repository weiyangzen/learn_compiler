# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_TCPMSS.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_TCPMSS.h`
Purpose: target payload for setting/clamping TCP MSS. Important symbols: `struct xt_tcpmss_info`, `XT_TCPMSS_CLAMP_PMTU`. Integration role: used by mangle rules to rewrite MSS or derive from PMTU; risks/study notes: `0xffff` is a sentinel, not a literal MSS.
