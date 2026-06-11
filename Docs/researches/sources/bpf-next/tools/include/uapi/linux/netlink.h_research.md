# Research: sources/bpf-next/tools/include/uapi/linux/netlink.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/netlink.h`
Purpose: foundational Netlink UAPI for socket families, message headers, flags, alignment helpers, error reporting, mmap rings, and generic attribute encoding. Important symbols include `NETLINK_*` family IDs, `sockaddr_nl`, `nlmsghdr`, `nlmsgerr`, `NLMSG_*` helper macros, socket options (`NETLINK_EXT_ACK`, etc.), mmap structs, `nlattr`, `NLA_*` alignment/type flags, and `nla_bitfield32`; dependencies are `linux/kernel.h`, `linux/socket.h`, and `linux/types.h`. Integration role: this header underpins rtnetlink, generic netlink, and any other netlink-based ABI in this subset. Risks/study notes: correctness depends on strict alignment/length walking, `nla_type` packs flag bits into the type field, and extended ACK parsing requires awareness of optional trailing TLVs.
