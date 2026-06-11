# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_tuple_common.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_tuple_common.h`
- Purpose: Shared tuple-direction and manipulable protocol-part definitions used by conntrack/NAT UAPIs.
- Important symbols/deps: `enum ip_conntrack_dir`, `union nf_conntrack_man_proto`, and `CTINFO2DIR(ctinfo)`; pulls in netfilter and conntrack-common definitions.
- Integration/risk/study notes: This is a foundational type header reused by NAT and helper APIs; all fields are in network order, which matters for userland marshalling.
