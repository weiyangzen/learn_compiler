# Research: sources/bpf-next/drivers/net/nlmon.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/nlmon.c`
Implements the `nlmon` rtnl link type for monitoring netlink traffic through the `netlink_tap` API. The device is simple: open/close add/remove a tap, transmit just drops and counts the skb, and stats expose received netlink bytes/packets. Dependencies are core netdevice/rtnl-link APIs and netlink tap support. Study notes: this is intentionally minimal, with `ARPHRD_NETLINK`, no queueing, fixed MTU defaults based on `NLMSG_GOODSIZE`, and validation that rejects `IFLA_ADDRESS`.
