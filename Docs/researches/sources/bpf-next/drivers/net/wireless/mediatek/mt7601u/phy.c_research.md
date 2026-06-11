# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/phy.c

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/phy.c`
- Purpose: RF/BBP register accessors plus channel setup, temperature/TSSI compensation, AGC tuning, and runtime calibration.
- Important symbols: low-level accessors `mt7601u_rf_wr/rr/rmw` and `mt7601u_bbp_wr/rr/rmw/rmc`; channel switching in `__mt7601u_phy_set_channel()`; periodic work handlers `mt7601u_phy_calibrate()` and `mt7601u_phy_freq_cal()`.
- Calibration flow: `mt7601u_init_cal()` runs MCU calibrations (`MCU_CAL_R`, `TXDCOC`, `LOFT`, `TXIQ`, `RXIQ`, `DPD`), RX DC calibration, TSSI DC/gain calibration, and temperature compensation. Runtime paths keep TSSI-based TX power and RF frequency offset aligned.
- Dependencies/integration: uses EEPROM tables (`eeprom.h`, `initvals_phy.h`), MCU commands from `mcu.c`, tracepoints from `trace.h`, and register definitions from `regs.h`. Work scheduling ties into mac80211 via `ieee80211_queue_delayed_work()`.
- Risks: many routines assume firmware/WLAN state bits are already correct; calibration logic uses magic thresholds and hardware timings from vendor code; several flows tolerate read failures or partial progress, which may complicate debugging power/range issues.
- Study notes: `mt7601u_bbp_r47_get()` is a key indirect sensor read helper; `mt7601u_tssi_cal()` is the main closed-loop TX power adjustment routine.
