# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_devgroup.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_devgroup.h`
Purpose: match payload for interface-group matching. Important symbols: `xt_devgroup_flags`, group/mask fields for src/dst devices. Integration role: lets rules match kernel device-group metadata rather than names; risks/study notes: behavior depends on devgroup assignments external to this ABI.
