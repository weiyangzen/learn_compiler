# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_REJECT.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_REJECT.h`
Purpose: IPv4 reject target ABI. Important symbols: `enum ipt_reject_with`, `struct ipt_reject_info`. Integration role: chooses ICMP unreachable/reply or TCP reset behavior for rejected IPv4 packets; risks/study notes: enum numeric values are wire/userspace ABI.
