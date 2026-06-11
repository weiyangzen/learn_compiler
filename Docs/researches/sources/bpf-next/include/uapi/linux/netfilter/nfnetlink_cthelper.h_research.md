# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_cthelper.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_cthelper.h`
Purpose: netlink ABI for conntrack helper registration/policy. Important symbols: `NFNL_MSG_CTHELPER_*`, `NFCTH_*` attribute families for helper tuple, policy sets, and status. Integration role: lets userspace describe helper instances and expectation policies; risks/study notes: multiple policy-set slots are explicit ABI and not an extensible list.
