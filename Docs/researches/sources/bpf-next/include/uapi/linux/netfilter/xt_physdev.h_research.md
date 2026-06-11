# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_physdev.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_physdev.h`
Purpose: bridge physical-device match ABI. Important symbols: op bits, `xt_physdev_info` with in/out device names and wildcard masks. Integration role: matches bridged packets by enslaved physical device context; risks/study notes: string-mask semantics are inherited from xtables iface matching.
