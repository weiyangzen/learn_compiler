# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_cttimeout.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_cttimeout.h`
Purpose: netlink schema for protocol-specific conntrack timeout tables. Important symbols: `IPCTNL_MSG_TIMEOUT_*`, `CTA_TIMEOUT_*` plus per-protocol timeout attribute enums for TCP/UDP/SCTP/DCCP/ICMP/GRE; depends on `nfnetlink.h`. Integration role: userspace can define named timeout policies and defaults; risks/study notes: protocol-specific nested payload type must match `L4PROTO`, and `CTNL_TIMEOUT_NAME_MAX` constrains names.
