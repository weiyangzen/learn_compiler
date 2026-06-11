# Research: sources/bpf-next/include/uapi/linux/ncsi.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/ncsi.h`
- Purpose: Netlink command and attribute schema for NCSI package/channel discovery and control on network devices.
- Important symbols/deps: Commands like `NCSI_CMD_PKG_INFO`, `SET_INTERFACE`, `SEND_CMD`, `SET_PACKAGE_MASK`, `SET_CHANNEL_MASK`; top-level attrs `NCSI_ATTR_*`; nested package/channel attr enums.
- Integration/risk/study notes: This is a schema header with rich comment-level documentation of required attrs per command; study nested package/channel list organization and mask-setting commands for control-plane tooling.
