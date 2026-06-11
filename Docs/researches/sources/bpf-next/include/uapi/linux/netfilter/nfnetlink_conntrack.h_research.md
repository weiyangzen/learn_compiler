# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_conntrack.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_conntrack.h`
Purpose: conntrack/expectation netlink schema. Important symbols: `IPCTNL_MSG_*`, large `CTA_*` attribute enums for tuples, protoinfo, counters, NAT, expectations, stats, filters; depends on `nfnetlink.h`. Integration role: central ABI for ctnetlink dumps, updates, stats, NAT/expectation objects, and userland conntrack tools; risks/study notes: many enums contain deprecated aliases/obsolete fields, and nested attribute interpretation depends strictly on parent type.
