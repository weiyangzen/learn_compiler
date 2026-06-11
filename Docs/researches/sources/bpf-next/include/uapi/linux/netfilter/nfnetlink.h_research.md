# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink.h`
Purpose: base nfnetlink transport header and subsystem/group numbering. Important symbols: `struct nfgenmsg`, `NFNL_SUBSYS_*`, `NFNL_MSG_BATCH_BEGIN/END`, `enum nfnl_batch_attributes`; depends on `linux/types.h` and userspace compat macros in `nfnetlink_compat.h`. Integration role: all netfilter netlink families build message type encoding and batching on this file; risks/study notes: subsystem IDs and message split (`subsys`,`op`) are wire ABI.
