# Research: sources/bpf-next/include/uapi/linux/ethtool_netlink_generated.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/ethtool_netlink_generated.h`
- Purpose: auto-generated UAPI for the ethtool netlink protocol from `Documentation/netlink/specs/ethtool.yaml`; declares family name/version, message IDs, and the bulk of nested attribute enums.
- Important symbols: `ETHTOOL_GENL_NAME`, `ETHTOOL_GENL_VERSION`, header flags (`ETHTOOL_FLAG_*`), many `ETHTOOL_A_*` attribute namespaces, user/kernel message enums (`ETHTOOL_MSG_*`), and monitor multicast group name.
- Dependencies/integration/risk: consumed by userspace netlink clients and kernel handlers; attribute numbering and message IDs are ABI. Being generated means manual edits are wrong by design; regeneration path is explicitly documented.
