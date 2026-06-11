# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_NFLOG.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_NFLOG.h`
Purpose: target payload for NFLOG logging. Important symbols: default group/threshold, `XT_NFLOG_F_COPY_LEN`, `struct xt_nflog_info`. Integration role: controls nflog group, copy length, prefix, and batching threshold; risks/study notes: copy length is only meaningful when flagged.
