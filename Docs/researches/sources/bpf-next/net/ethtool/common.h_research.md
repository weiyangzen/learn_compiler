# Research: sources/bpf-next/net/ethtool/common.h

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/common.h`
Purpose: local declarations for the shared ethtool helpers and exported naming tables. Important symbols/configuration: `ETHTOOL_DEV_FEATURE_WORDS`, `ETHTOOL_LINK_MODE()` macro for composing bit indices, timestamping count macros, extern declarations for naming arrays, RSS/timestamp/channel helper prototypes, and `ethtool_rss_notify()` compiled as a stub when `CONFIG_ETHTOOL_NETLINK` is off. Integration role: the common include used across request-handler sources in this directory. Study note: this header exposes both generic helper APIs and global ops pointers (`ethtool_phy_ops`, `ethtool_pse_ops`), so it is the main cross-file dependency surface for the ethtool netlink implementation.
