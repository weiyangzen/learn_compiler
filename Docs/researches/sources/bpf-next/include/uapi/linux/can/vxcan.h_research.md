# Research: sources/bpf-next/include/uapi/linux/can/vxcan.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/can/vxcan.h`
Minimal netlink-info enum for vxcan virtual CAN peer creation. It only defines `VXCAN_INFO_UNSPEC`, `VXCAN_INFO_PEER`, and `VXCAN_INFO_MAX`, so it acts as a tiny attribute namespace shared with link creation/configuration code elsewhere. There are no includes or structs, which signals this is purely symbolic UAPI. Study note: all operational semantics are outside this header; here the stable value assignment is the main artifact.
