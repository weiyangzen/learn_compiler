# Research: sources/bpf-next/net/ethtool/features.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/features.c`
Purpose: netlink GET and SET support for netdev feature flags (`hw`, `wanted`, `active`, `nochange`). Important symbols: `features_prepare_data()`, `features_fill_reply()`, `ethnl_set_features()`, the local bitmap/feature conversion helpers, and `features_send_reply()` which emits post-apply diffs. Dependencies/integration: reads `dev->hw_features`, `wanted_features`, `features`, updates them under RTNL plus `netdev_lock_ops()`, invokes `__netdev_update_features()`, and uses shared bitset marshalling with `netdev_features_strings`. Risks/study notes: only `NETIF_F_ETHTOOL_BITS` are mutable through this path; set replies report the effective delta between requested and applied state rather than a full snapshot, which matters because drivers may silently clamp or transform requests during feature recomputation.
