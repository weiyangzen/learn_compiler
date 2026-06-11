# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_dscp.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_dscp.h`
Purpose: DSCP/TOS match ABI. Important symbols: `XT_DSCP_MASK/SHIFT/MAX`, `xt_dscp_info`, `xt_tos_match_info`. Integration role: shared by IPv4/IPv6 DSCP and TOS matches and reused by ECN code; risks/study notes: callers must distinguish DSCP value encoding from full header byte encoding.
