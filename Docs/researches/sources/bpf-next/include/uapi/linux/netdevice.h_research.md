# Research: sources/bpf-next/include/uapi/linux/netdevice.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netdevice.h`
- Purpose: Small public header for generic network-device constants layered on top of `if.h`/`if_link.h`/Ethernet headers.
- Important symbols/deps: `MAX_ADDR_LEN`, `INIT_NETDEV_GROUP`, interface name assignment types (`NET_NAME_*`), media port enum values (`IF_PORT_*`), and hardware address assignment types (`NET_ADDR_*`).
- Integration/risk/study notes: This is mostly shared vocabulary used by other netdev interfaces; constants are simple, but they classify device identity/origin in sysfs and rtnetlink-visible contexts.
