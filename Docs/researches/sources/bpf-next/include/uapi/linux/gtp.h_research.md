# Research: sources/bpf-next/include/uapi/linux/gtp.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/gtp.h`
Purpose: Minimal generic-netlink UAPI for GTP PDP context management.
Important symbols: multicast group name `GTP_GENL_MCGRP_NAME`, command enum `GTP_CMD_*`, version enum `GTP_V0/V1`, and attribute enum `GTPA_*`.
Dependencies/integration: No includes here; this is a family-specific schema layered on generic netlink infrastructure defined elsewhere.
Risks/study notes: Attribute names encode protocol-version splits (`GTPA_TID` only for v0, `GTPA_I_TEI/O_TEI` for v1). `GTPA_SGSN_ADDRESS` is kept as a legacy alias to `GTPA_PEER_ADDRESS`.
