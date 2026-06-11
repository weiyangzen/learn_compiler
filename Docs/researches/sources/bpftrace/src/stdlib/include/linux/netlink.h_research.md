# Research: sources/bpftrace/src/stdlib/include/linux/netlink.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/netlink.h`
- Purpose: foundational UAPI for netlink sockets, message headers, alignment/layout helpers, attribute headers, socket options, and policy-description enums.
- Important symbols: protocol numbers (`NETLINK_ROUTE`, `NETLINK_GENERIC`, etc.), `struct sockaddr_nl`, `struct nlmsghdr`, message flags (`NLM_F_*`), layout macros (`NLMSG_ALIGN`, `NLMSG_NEXT`, `NLMSG_OK`, etc.), control message types (`NLMSG_ERROR`, `NLMSG_DONE`), `struct nlmsgerr` and `nlmsgerr_attrs`, mmap structs, `struct nlattr`, `NLA_F_*`, `struct nla_bitfield32`, and policy enums (`netlink_attribute_type`, `netlink_policy_type_attr`).
- Dependencies: `linux/const.h`, `linux/socket.h`, `linux/types.h`.
- Integration role: shared binary framing for all netlink families, including rtnetlink and the auto-generated `netdev` family above.
- Risks/study notes: attribute and message alignment rules are critical; nested/net-byteorder flags live inside `nla_type`, so parsers must mask with `NLA_TYPE_MASK` before switching on type.
