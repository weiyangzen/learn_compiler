# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_DSCP.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_DSCP.h`
Purpose: target payloads for setting DSCP/TOS. Important symbols: `xt_DSCP_info`, `xt_tos_target_info`, plus include of match-side `xt_dscp.h`. Integration role: write-side complement to DSCP/TOS matches; risks/study notes: values are raw header-field encodings, so callers must pre-mask/shift correctly.
