# Research: sources/bpftool/include/uapi/linux/netlink.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/netlink.h`
- Purpose: core netlink UAPI definitions: protocols, message header/layout, flags, socket options, mmap support, and attribute encoding.
- Important symbols: `NETLINK_*` families, `struct sockaddr_nl`, `struct nlmsghdr`, `NLM_F_*`, `NLMSG_*` alignment/accessor macros, `struct nlmsgerr`, `enum nlmsgerr_attrs`, `struct nlattr`, `NLA_F_*`, `NLA_ALIGN`, `struct nla_bitfield32`.
- Dependencies: includes `<linux/kernel.h>`, `<linux/socket.h>`, `<linux/types.h>`; some macros rely on alignment helpers from kernel headers.
- Integration role: base ABI for `if_link.h` and traffic-control headers. Any userspace code building/parsing rtnetlink messages depends on these structures and alignment rules.
- Risks: alignment helpers (`NLMSG_ALIGN`, `NLA_ALIGN`) are binary-format critical. Miscomputed lengths or misuse of nested/net-byte-order flags produce malformed netlink messages.
- Study notes: keep track of the two-layer framing: `nlmsghdr` for whole messages, `nlattr` for TLV payloads inside them.
