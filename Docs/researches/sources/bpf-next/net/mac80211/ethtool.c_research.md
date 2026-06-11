# Research: sources/bpf-next/net/mac80211/ethtool.c

Source group: `group-004090-8b95087357ad`
Grouped report: `Docs/researches/groups/group-004090-8b95087357ad_research.md`

## `sources/bpf-next/net/mac80211/ethtool.c`
Purpose: mac80211’s `ethtool_ops` implementation for per-interface driver info, ring parameters, register metadata, and aggregated station/channel statistics exposed through `ethtool`.

Important symbols/configuration:
- `ieee80211_ethtool_ops` wires mac80211 into generic ethtool hooks.
- `ieee80211_set_ringparam()` and `ieee80211_get_ringparam()` translate netdev requests to driver callbacks `drv_set_ringparam()` / `drv_get_ringparam()`, rejecting unsupported `rx_mini_pending` and `rx_jumbo_pending`.
- `ieee80211_gstrings_sta_stats` and `STA_STATS_LEN` define the fixed mac80211 stats prefix.
- `ieee80211_get_sset_count()`, `ieee80211_get_strings()`, and `ieee80211_get_stats()` combine core mac80211 stats with driver-provided ethtool stats (`drv_get_et_*`).

Dependencies:
- Internal state from `ieee80211_i.h`, `sta_info.h`, `driver-ops.h`.
- cfg80211/netdev state via `dev->ieee80211_ptr->wiphy`, `station_info`, `survey_info`.
- Driver hooks are required for ring params, survey walks, and extra stats.

Integration role:
- For station mode, stats focus on the associated BSS STA via `sta_info_get_bss()`.
- For other interface types, stats aggregate across `local->sta_list` entries belonging to the device.
- Survey data appends channel frequency/noise/airtime counters after per-STA counters, then driver-specific counters are appended after `STA_STATS_LEN`.

Risks:
- The non-station path resets `i = 0` for each station, so counters are accumulated only into the same prefix slots; that is intentional aggregation, but `tx_handlers_drop` is re-written per station rather than summed.
- `signal`/`noise` values are cast to `u8` and stored in `u64`; negative dBm values become wrapped unsigned representations.
- Survey lookup linearly iterates `drv_get_survey()` until matching `survey.channel`, so behavior depends on driver survey ordering/completeness.

Study notes:
- The `guard(wiphy)(...)` pattern shows these paths require wiphy serialization around driver/mac80211 state access.
- `get_regs_len()`/`get_regs()` are effectively stubs: only `hw_version` is reported, with no register dump body.
