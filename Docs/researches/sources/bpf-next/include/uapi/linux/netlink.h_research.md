# Research: sources/bpf-next/include/uapi/linux/netlink.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netlink.h`
Purpose: generic netlink/socket netlink UAPI. Important symbols: netlink family numbers, `sockaddr_nl`, `nlmsghdr`, message flags/macros, `nlmsgerr` and extack attrs, socket options, mmap ring structs, `nlattr`, attribute policy enums. Integration role: foundational ABI for all netlink families in this manifest, including netfilter/nexthop/NFC; risks/study notes: alignment macros and attribute flag bits (`NLA_F_NESTED`, `NLA_F_NET_BYTEORDER`) are central parsing rules.
