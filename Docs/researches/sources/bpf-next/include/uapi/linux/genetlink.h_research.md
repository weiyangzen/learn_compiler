# Research: sources/bpf-next/include/uapi/linux/genetlink.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/genetlink.h`
Purpose: Core Generic Netlink UAPI shared by all generic-netlink families.
Important symbols: `GENL_NAMSIZ`, `GENL_MIN_ID/MAX_ID`, `struct genlmsghdr`, controller command enums `CTRL_CMD_*`, and attribute enums `CTRL_ATTR_*`/`CTRL_ATTR_OP_*`/`CTRL_ATTR_MCAST_GRP_*`/`CTRL_ATTR_POLICY_*`.
Dependencies/integration: Builds on `<linux/netlink.h>` and provides the framing and controller-family schema used by userland to discover generic-netlink families, ops, multicast groups, and policies.
Risks/study notes: Controller enums are ABI-stable numeric IDs; `GENL_HDRLEN` uses `NLMSG_ALIGN`, so message construction must honor netlink alignment.
