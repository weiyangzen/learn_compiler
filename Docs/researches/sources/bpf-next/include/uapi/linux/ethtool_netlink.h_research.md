# Research: sources/bpf-next/include/uapi/linux/ethtool_netlink.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/ethtool_netlink.h`
- Purpose: hand-written UAPI additions for the ethtool generic-netlink family, layered on top of `ethtool_netlink_generated.h`; defines the public flag aggregate `ETHTOOL_FLAG_ALL` and non-generated enums for cable-test, TDR, and stats-group semantics.
- Important symbols: cable result codes (`ETHTOOL_A_CABLE_RESULT_CODE_*`), wire-pair IDs, info-source IDs, test notification status, nested TDR attribute enums, and stats group IDs plus per-group counter IDs for PHY/MAC/CTRL/RMON/PHY counters.
- Dependencies/integration/risk: includes `<linux/ethtool.h>` and the generated header; values are ABI-facing netlink attribute IDs so ordering is stability-critical. Study the split between generated request/attribute skeletons and these manually maintained semantic enums.
