# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_CLASSIFY.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CLASSIFY.h`
Purpose: target payload for packet classifier priority setting. Important symbol: `struct xt_classify_target_info { __u32 priority; }`. Integration role: passes tc priority/classid-like value from iptables rule to kernel; risks/study notes: semantics depend on surrounding qdisc/classifier stack, not this header.
