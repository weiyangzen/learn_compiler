# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_quota.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_quota.h`
Purpose: quota match/target ABI. Important symbols: `XT_QUOTA_INVERT`, `xt_quota_info` with aligned 64-bit quota and opaque priv pointer. Integration role: decrements and tests byte quota across packets; risks/study notes: `pad` exists for alignment and should be preserved.
