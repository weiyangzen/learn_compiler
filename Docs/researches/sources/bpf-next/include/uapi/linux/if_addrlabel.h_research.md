# Research: sources/bpf-next/include/uapi/linux/if_addrlabel.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_addrlabel.h`
Purpose: Netlink UAPI for IPv6 address-label configuration.
Important symbols: `struct ifaddrlblmsg` and attributes `IFAL_ADDRESS` / `IFAL_LABEL`.
Dependencies/integration: Standalone small rtnetlink-family header used with address-label management.
Risks/study notes: `ifal_seq` suggests ordered update semantics; otherwise this is a very small, ABI-stable schema.
