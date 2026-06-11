# Research: sources/bpf-next/include/uapi/linux/cifs/cifs_netlink.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cifs/cifs_netlink.h`
Purpose: generic-netlink ABI for CIFS SWN notifications and registration. Important symbols: family/group names `CIFS_GENL_NAME`, `CIFS_GENL_MCGRP_SWN_NAME`, command enums `CIFS_GENL_CMD_*`, attribute enums `CIFS_GENL_ATTR_*`, and SWN-specific notification/resource-state enums. Dependencies/integration: integrates with generic netlink listeners for SMB witness/service-notification flows; attribute names show both registration and notify payload variants. Risks/study notes: attribute numbering is ABI-stable; several attributes carry secrets or endpoints (`USER_NAME`, `PASSWORD`, `IP`), so userspace should handle policy and logging carefully.
