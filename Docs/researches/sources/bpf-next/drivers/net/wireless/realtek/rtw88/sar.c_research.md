# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/sar.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sar.c`
- Purpose: common SAR power-limit storage, translation, and cfg80211 application.
- Important symbols: `rtw_query_sar()`, `rtw_set_sar_specs()`, internal `rtw_apply_sar()`, `rtw_sar_to_phy()`, static `rtw_common_sar_freq_ranges`, and exported `rtw_sar_capa`.
- Dependencies: current tx-power bases in `rtw_hal`, chip power granularity fields (`txgi_factor`, `max_power_index`), cfg80211 SAR APIs, and `rtw_phy_set_tx_power_level()`.
- Integration role: converts userspace SAR constraints from quarter-dBm cfg80211 units into per-path/per-rate offsets stored in `hal->sar`, then reapplies power tables for the current channel.
- Risks: only `RTW_SAR_SOURCE_COMMON` is implemented; source switching is rejected once another source is active. Frequency ranges intentionally omit `RTW_SAR_BAND_2`, leaving an apparent sparse band index layout.
- Study notes: the main subtlety is `rtw_sar_to_phy()` subtracting per-band base power, so stored values are relative limits, not absolute dBm.
