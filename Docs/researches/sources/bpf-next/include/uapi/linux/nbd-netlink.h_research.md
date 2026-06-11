# Research: sources/bpf-next/include/uapi/linux/nbd-netlink.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/nbd-netlink.h`
- Purpose: Generic-netlink schema for configuring and monitoring Network Block Device instances.
- Important symbols/deps: Defines family name/version/mcast group; top-level attrs like `NBD_ATTR_INDEX`, `NBD_ATTR_SOCKETS`, `NBD_ATTR_DEVICE_LIST`; nested schemas for device and socket lists; commands `NBD_CMD_CONNECT`, `DISCONNECT`, `RECONFIGURE`, `STATUS`.
- Integration/risk/study notes: This is the structured replacement/complement for legacy ioctl-based NBD management; understanding nesting is the main study task, especially repeated `*_ITEM` containers.
