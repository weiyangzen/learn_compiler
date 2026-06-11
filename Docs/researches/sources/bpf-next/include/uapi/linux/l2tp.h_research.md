# Research: sources/bpf-next/include/uapi/linux/l2tp.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/l2tp.h`
- Purpose: UAPI for L2TP-over-IP sockets plus generic-netlink control of L2TP tunnels and sessions.
- Important symbols: `sockaddr_l2tpip`, `sockaddr_l2tpip6`, netlink commands `L2TP_CMD_*`, attributes `L2TP_ATTR_*`, nested stats attrs, and enums for pseudowire type, encapsulation, L2-specific sublayer, sequencing, and debug flags.
- Dependencies/configuration: depends on socket/IPv4/IPv6 UAPIs; netlink userspace must interpret attribute types exactly as documented in comments.
- Integration role: supports both socket address binding for L2TPv3 over IP and control-plane creation/deletion/query of tunnels/sessions via generic netlink family `"l2tp"`.
- Risks: many attrs are explicitly marked unused; userspace should not rely on them becoming functional. Several fields are variable-type TLVs, so type/length validation matters.
- Study notes: the comments above `L2TP_CMD_*` are effectively the command schema; they are the quickest way to map which attrs belong to which operation.
