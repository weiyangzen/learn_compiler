# Research: sources/bpf-next/net/ethtool/common.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/common.c`
Purpose: shared ethtool core data and helpers: string tables for userspace naming, legacy/settings conversion, channel-limit validation, RX flow-hash context allocation/resizing, timestamp-provider selection, ringparam config normalization, PHY-op registration, and link-mode metadata. Important symbols: exported tables like `netdev_features_strings`, `link_mode_names`, `link_mode_params`; helpers such as `convert_legacy_settings_to_link_ksettings()`, `ethtool_check_max_channel()`, `ethtool_rxfh_ctx_alloc()`, `__ethtool_get_ts_info()`, `ethtool_rxfh_{indir,ctxs}_{can_resize,resize}()`, and `ethtool_params_from_link_mode()`. Dependencies/integration: deeply tied to `ethtool_ops`, PHY topology, XArray/RCU/mutex locking, ptp/hwtstamp infrastructure, and `net/core/dev.h` helpers. Risks/study notes: this file encodes a lot of userspace-visible naming ABI, so enum growth must keep arrays and `static_assert`s in sync; many RSS helpers require RTNL or `rss_lock`; channel validation is intentionally conservative and may reject shrinks if existing RXNFC/RSS state would become invalid.
