# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/sar.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/sar.c`
- Purpose: implements SAR transmit-power limiting and TAS (dynamic antenna/power state adjustment) for `rtw89`, with two SAR sources: cfg80211 “common” SAR and ACPI-provided SAR.
- Important symbols: `rtw89_query_sar()`, `rtw89_ops_set_sar_specs()`, `rtw89_sar_init()`, `rtw89_sar_track()`, `rtw89_tas_reset()`, `rtw89_tas_scan()`, `rtw89_tas_chanctx_cb()`. `rtw89_sar_handlers[]` abstracts source-specific query logic and scaling factors.
- Configuration/data model: common SAR uses `rtw89_common_sar_freq_ranges[]` and `rtw89_sar_capa`; ACPI SAR uses per-table/per-regd/per-path entries and optional `downgrade_2tx`. TAS constants are encoded in quarter-dBm units via `RTW89_TAS_*`.
- Dependencies: ACPI helpers (`rtw89_acpi_*`), region lookup (`rtw89_regd_get()`), channel helpers (`rtw89_chan_get()`, `rtw89_get_6ghz_span()`), tx power reprogramming (`rtw89_core_set_chip_txpwr()`), firmware TAS trigger, and dB/linear conversions from `util.c`.
- Integration role: feeds final per-channel SAR value to MAC units through `rtw89_query_sar()`, applies user SAR via cfg80211 op, initializes ACPI SAR at bring-up, and periodically tracks ACPI/TAS changes to reprogram chip tx power.
- Risks: heavy dependence on correct frequency-to-subband mapping, especially 6 GHz span edge cases; common SAR overrides ACPI by design; ACPI path-specific logic changes min/max behavior when `support_sar_by_ant`; most paths assume `wiphy` lock is held.
- Study notes: TAS is effectively a small state machine (`DPR_OFF`, `DPR_ON`, `STATIC_SAR`) driven by rolling TX-power and TX-ratio history; the unit conversions between SAR factor, TAS factor, and MAC factor are central to correctness.
