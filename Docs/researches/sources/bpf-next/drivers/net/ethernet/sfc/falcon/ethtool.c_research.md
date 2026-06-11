# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/ethtool.c

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/ethtool.c`
Purpose: Falcon-specific ethtool implementation for older `ef4` devices, exposing diagnostics, stats, self-tests, queue sizing, pause/WoL, RX classifier control, RSS, module EEPROM/info, and link settings.

Important symbols/configuration:
- `struct ef4_sw_stat_desc` and `ef4_sw_stat_desc[]`: Falcon software stats table; smaller and older than the shared `sfc` version.
- `EF4_ETHTOOL_EEPROM_MAGIC`: ethtool EEPROM magic constant, though not exercised in the visible excerpt.
- Driver info and register access:
  - `ef4_ethtool_get_drvinfo()`, `get_regs_len()`, `get_regs()`.
- Self-test/stat helpers:
  - `ef4_fill_test()`, `ef4_fill_loopback_test()`, `ef4_ethtool_fill_self_tests()`, `ef4_describe_per_queue_stats()`, `ef4_ethtool_get_stats()`, `ef4_ethtool_self_test()`.
- Interrupt moderation and ring sizing:
  - `ef4_ethtool_get/set_coalesce()`, `get/set_ringparam()`.
- Link/pause/WoL/reset:
  - `get/set_link_ksettings()`, `get/set_pauseparam()`, `get/set_wol()`, `reset()`.
- RX classification/RSS:
  - `get/set_rxnfc()`, `get_class_rule()`, `set_class_rule()`, `get_rxfh_fields()`, `get_rxfh_indir_size()`, `get/set_rxfh()`.

Dependencies:
- Uses Falcon internals from `efx.h`, filter code, `nic.h`, `selftest.h`, and PHY ops via `efx->phy_op`.
- Many operations route through type hooks (`describe_stats`, `update_stats`, `rx_push_rss_config`, `set_id_led`, `map_reset_flags`) or PHY ops.

Integration role:
- Provides the concrete `const struct ethtool_ops ef4_ethtool_ops` bound in `ef4_register_netdev()`.
- Translates user ethtool requests into Falcon queue resizing, flow-control changes, RSS programming, register dumps, and filter table changes.

Risks:
- Like the shared version, filter translation is strict and only supports exact mask patterns; unsupported rules are rejected.
- `ef4_ethtool_fill_self_tests()` dereferences `tests` despite callers in this file sometimes passing `NULL`; this is a visible point that merits verification against actual call paths or macro behavior elsewhere.
- RSS support is hardware-revision sensitive: older Falcon revisions report limited or no RSS tuple configurability and disallow key changes.
- `set_ringparam()` can trigger full channel reallocation, making ethtool queue resizing an operationally heavy action.

Study notes:
- This file is a useful contrast with `ethtool_common.c`: same broad responsibilities, but older hardware uses `phy_op` rather than MCDI, lacks RSS contexts, and has narrower stats/RSS capabilities.
- Start from `ef4_ethtool_ops` to see the complete user-facing ethtool surface for Falcon.
