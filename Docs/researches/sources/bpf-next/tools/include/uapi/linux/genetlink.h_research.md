# Research: sources/bpf-next/tools/include/uapi/linux/genetlink.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/genetlink.h`
Purpose: Generic Netlink framing and controller-family attribute/command definitions. Important symbols are `struct genlmsghdr`, `GENL_HDRLEN`, capability flags (`GENL_CMD_CAP_*`), reserved family IDs, and the controller enums (`CTRL_CMD_*`, `CTRL_ATTR_*`); dependencies are `linux/types.h` and `linux/netlink.h`. Integration role: this is the common envelope for generic-netlink families and the schema for introspecting them through the controller family. Risks/study notes: consumers need to distinguish static reserved IDs from dynamically allocated families, and attribute nesting is not described structurally here beyond enum values.
