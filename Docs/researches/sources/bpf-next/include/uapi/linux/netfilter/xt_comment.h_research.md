# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_comment.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_comment.h`
Purpose: no-op metadata payload for rule comments. Important symbol: `XT_MAX_COMMENT_LEN`, `struct xt_comment_info`. Integration role: stores userspace annotation in ruleset blobs; risks/study notes: comment text is ABI payload but semantically ignored by packet path.
