# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_CHECKSUM.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CHECKSUM.h`
Purpose: target payload for checksum-filling target. Important symbols: `XT_CHECKSUM_OP_FILL`, `struct xt_CHECKSUM_info`. Integration role: tells kernel to fill checksum fields, typically for bridged/virt traffic; risks/study notes: only one bit is defined, so unknown bits should be rejected by consumers.
