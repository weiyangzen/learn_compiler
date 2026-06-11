# Research: sources/bpf-next/include/linux/ethtool.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/ethtool.h`
Main in-kernel ethtool API surface. It defines compat command structs, many stats/state/config structs (RSS contexts, ring/coalesce settings, EEE, PHY/MAC/FEC/RMON/timestamp/MM state), the large `struct ethtool_ops` callback table, helper functions for RSS contexts and link-mode bitmaps, and MAC Merge software-verification support via `struct ethtool_mmsv`. Dependencies are extensive: netdevice, netlink extack, PHY, timer, bitmap, UAPI ethtool and generated netlink enums. Integration role is central policy/driver contract for both ioctl-style and netlink-style ethtool operations. Risks are ABI breadth and optionality: many callbacks are nullable, some state structs must preserve `ETHTOOL_STAT_NOT_SET`, and bitfields/capability flags must match user-visible netlink/ioctl behavior exactly.
