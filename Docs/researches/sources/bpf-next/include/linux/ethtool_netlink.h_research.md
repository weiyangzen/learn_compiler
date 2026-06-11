# Research: sources/bpf-next/include/linux/ethtool_netlink.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/ethtool_netlink.h`
Netlink-side helpers layered on top of ethtool core. It defines `__ETHTOOL_LINK_MODE_MASK_NWORDS`, pause-stat count math, notification group enum, cable-test notification/reporting APIs, stats aggregation helpers, `ethtool_dev_mm_supported()`, and `ethnl_pse_send_ntf()`, all behind `CONFIG_ETHTOOL_NETLINK` with `-EOPNOTSUPP` or empty fallbacks otherwise. Dependencies are UAPI ethtool netlink definitions, `linux/ethtool.h`, and `netdevice`. Integration is the kernel’s ethtool netlink implementation and PHY cable-test reporting path. Risk is mostly feature-detection discipline: callers must handle stubs and capability absence cleanly.
