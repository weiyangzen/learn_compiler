# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/phy.c

Source group: `group-002897-1bd94355b145`
Grouped report: `Docs/researches/groups/group-002897-1bd94355b145_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/phy.c`

Purpose: central PHY-layer implementation for the `rtw89` Realtek WLAN driver. It bridges mac80211 station/channel state, chip-generation abstractions, firmware H2C/C2H messaging, RF/BB register programming, dynamic PHY algorithms, calibration orchestration, and transmit-power policy.

Important symbols/configuration:
- Rate adaptation and per-station setup:
  - `get_max_amsdu_len()`, `get_{mcs,he,eht}_ra_mask()`, `rtw89_phy_ra_sta_update()`, `rtw89_phy_ra_update_sta_link()`, `rtw89_phy_ra_assoc()`.
  - Builds `struct rtw89_ra_info` from station capabilities, RSSI, bandwidth, NSS, GI/LTF, configured bitrate masks, and optional fixed rate patterns.
  - `__rtw89_phy_rate_pattern_vif()` derives one-rate “pattern” overrides from `cfg80211_bitrate_mask`.
- RF/BB register access and initialization:
  - RF access families `rtw89_phy_{read,write}_rf{,_v1,_v2,_v3}` handle chip-generation-specific direct/SWSI/HWSI/SW_SI transports.
  - `rtw89_phy_init_reg()` interprets conditional PHY tables via “headline”/branch encoding and dispatches to config callbacks.
  - `rtw89_phy_init_bb_reg()`, `rtw89_phy_init_rf_reg()`, `rtw89_phy_init_rf_nctl()` apply chip/fw-provided tables and stage RF register batches for firmware H2C.
- TX power control:
  - Antenna gain and SAR/TPE integration in `rtw89_phy_ant_gain_*()`, `rtw89_phy_read_txpwr_limit()`, `rtw89_phy_read_txpwr_limit_ru()`.
  - AX power table writers `rtw89_phy_set_txpwr_{byrate,offset,limit,limit_ru}_ax()` serialize structured per-rate/per-bandwidth limits into MAC registers.
  - TSSI helpers fill firmware commands from efuse/thermal tracking data: `rtw89_phy_rfk_tssi_fill_fwcmd_*()`.
- Calibration and firmware reporting:
  - RFK wait/report path: `rtw89_phy_rfk_report_prep()`, `rtw89_phy_rfk_report_wait()`, `rtw89_phy_rfk_*_and_wait()`.
  - C2H handlers parse RA reports, low-power reports, scan reports, RFK logs/reports: `rtw89_phy_c2h_handle()` plus handler tables.
- Dynamic PHY algorithms:
  - CFO tracking: `rtw89_phy_cfo_*()` adjusts crystal cap and DCFO compensation from packet CFO statistics.
  - DIG/PD: `rtw89_phy_dig_*()` computes gain code / packet-detect thresholds from RSSI and false-alarm environment data.
  - Environment monitor / CCX / NHM / IFS-CLM: `rtw89_phy_env_monitor_*()`, `rtw89_phy_nhm_*()`.
  - EDCCA: `rtw89_phy_edcca_*()` computes scan/runtime thresholds.
  - UL TB/OFDMA tuning, TX path diversity, antenna diversity, thermal protection, RSSI/thermal statistics.

Dependencies visible in this file:
- Internal driver subsystems via headers: ACPI (`acpi.h`), channel state (`chan.h`), coexistence (`coex.h`), firmware transport (`fw.h`), MAC operations (`mac.h`), PHY defs (`phy.h`), power-save (`ps.h`), register definitions (`reg.h`), SAR (`sar.h`), Tx/Rx (`txrx.h`), utilities (`util.h`).
- Heavy use of chip ops/tables through `rtwdev->chip`, especially `phy_def`, `ops`, `mac_def`, register tables, and per-generation masks.
- Depends on mac80211/cfg80211 types and semantics: `ieee80211_sta`, `ieee80211_link_sta`, bitrate masks, HE/EHT capability fields, channel frequency helpers, station iteration APIs.
- Firmware ABI is encoded in `rtw89_fw_h2c_*`, C2H report structs, RF register page packing, and RFK report completion state.

Integration role:
- This file is effectively the PHY control-plane hub for the driver.
- Upper layers feed it station/channel/regulatory state; it converts that into register writes and firmware commands.
- Lower-level chip-specific code plugs in via `struct rtw89_phy_gen_def` and chip ops; `rtw89_phy_gen_ax` at the end shows the AX generation binding points.
- Runtime watchdog-style features (`rtw89_phy_*_track`) are likely called from periodic driver maintenance paths.

Risks and subtle points:
- Very high hardware/firmware coupling: many “magic” thresholds, register addresses, masks, timing loops, and chip-ID conditionals.
- Conditional table interpreter in `rtw89_phy_init_reg()` is easy to break; matching depends on encoded headline/branch values rather than explicit structures.
- RF read/write variants must match chip transport correctly; wrong path/address/mask handling can silently corrupt hardware state.
- Rate adaptation logic mixes capability-derived masks, RSSI floors, cfg80211 masks, and firmware-specific mode encodings; regressions can show up as poor throughput rather than obvious failures.
- Power-limit code combines regulatory limits, DA/antenna-gain offsets, SAR, and 6 GHz TPE constraints; unit conversions (`rf`/`mac`/`bb`) are easy to misuse.
- CFO/DIG/EDCCA/environment-monitor paths are intertwined; tuning one algorithm can destabilize others under load or MCC/MLO/DBCC modes.
- Some multi-station CFO code appears intentionally incomplete or placeholder-like for throughput weighting (`tp=tbd`, `cfo_khz_all_tp_wgt` not accumulated), so behavior should be read cautiously.

Study notes:
- Read in slices, not top-to-bottom: RA, RF register IO, TX power, RFK/C2H, CFO/DIG, env monitor, EDCCA, ant/path diversity.
- Treat `rtw89_phy_gen_ax` as the summary of what a chip generation must provide.
- When tracing behavior, follow data ownership through `rtwdev`: `chip`, `hal`, `fw.elm_info`, `regulatory`, `sar`, per-BB context, and per-station/per-link structs.
- For ABI-sensitive work, pay attention to packed report formats, bitfield extraction macros, and the exact ordering used when serializing power tables and RF-reg H2C pages.
