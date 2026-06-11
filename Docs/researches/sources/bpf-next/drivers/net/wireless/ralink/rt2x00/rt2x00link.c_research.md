# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00link.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00link.c`
- Purpose: generic link-quality tracking, antenna diversity, periodic tuner work, periodic watchdog work, and RSSI-based LED updates.
- Important symbols: `DEFAULT_RSSI`, antenna diversity helpers, `rt2x00link_update_stats`, `rt2x00link_start/stop/reset_tuner`, `rt2x00link_tuner`, `rt2x00link_start/stop_watchdog`, `rt2x00link_register`.
- Dependencies: EWMA RSSI support, delayed work, core link/antenna structs from `rt2x00.h`, driver callbacks for `link_stats`, `link_tuner`, `gain_calibration`, `vco_calibration`, and `watchdog`.
- Integration role: shared periodic control loop run by the generic core once the radio is up; backend drivers provide chip-specific calibration/tuning implementations.
- Risks: antenna diversity changes live antenna configuration and resets quality statistics; bad thresholds or backend antenna programming can destabilize reception. Tuner runs under `conf_mutex` to avoid races with reconfiguration, indicating concurrent access risk.
- Study notes: software diversity alternates between evaluation and sampling phases every other tuning interval; only STA mode feeds most of the signal-quality logic.
