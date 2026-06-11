# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk.c

Source group: `group-002906-31f0d3551383`
Grouped report: `Docs/researches/groups/group-002906-31f0d3551383_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk.c`

Purpose: RTL8852C RF calibration and tracking implementation. It contains the chip-specific procedures for RCK, DACK/ADDCK/DRCK, IQK, RX DCK, DPK, TSSI programming, LCK tracking, and RF bandwidth/channel control.

Important symbols/configuration:
- Register backup sets: `rtw8852c_backup_bb_regs`, `rtw8852c_backup_rf_regs` protect state around intrusive calibration.
- Calibration tables/constants: RXK/TXK gain arrays, DPK KIP registers, TSSI DE addresses, retry thresholds, version markers (`RTW8852C_IQK_VER`, `RTW8852C_DPK_VER`, `RXDCK_VER_8852C`).
- Path selection helper `_kpath()` centralizes DBCC-aware choice of `RF_A`, `RF_B`, or `RF_AB`.
- DACK flow: `_drck()`, `_addck()`, `_dack_s0/_s1()`, `_dac_cal()`, exported via `rtw8852c_dack()`.
- IQK flow: `_iqk_*` family performs LOK, TXK, RXK, narrowband/wideband selection, state restore, and per-path bookkeeping; exported via `rtw8852c_iqk()`.
- RX DCK flow: `_set_rx_dck()`, `_rx_dck_rek_check()`, `_rx_dck_recover()`, tracking in `rtw8852c_rx_dck_track()`.
- DPK flow: `_dpk_*` family handles reload/bypass decisions, AGC loop, MDPD programming, thermal/txagc tracking, and path on/off control.
- TSSI flow: `_tssi_*` functions program system state, thermal-offset tables, efuse-derived DE values, slope/alignment/track setup, and continuous mode enable.
- RF channel/bandwidth helpers at the end: `_ctrl_ch()`, `_ctrl_bw()`, `_rxbb_bw()`, wrapped by `rtw8852c_set_channel_rf()`.

Dependencies/integration:
- Relies on common PHY/RF read-write helpers, BTC notifications, channel lookup, EWMA thermal state, and RFK table parsers such as `rtw89_rfk_parser()` and `rtw89_rfk_parser_by_cond()`.
- Uses many table objects declared elsewhere (`rtw8852c_rfk_table.h`, `rtw8852c_table.h`) for bulk register programming.
- Called from `rtw8852c.c` through chip ops and RFK lifecycle hooks.

Risks:
- Calibration procedures are highly stateful and side-effect-heavy; they disable AGC/TSSI/ADC paths, stop scheduler TX, rewrite RF modes, then restore.
- Extensive polling/timeouts imply sensitivity to timing and silicon revision; failures often only set flags or log debug messages.
- Large numbers of magic constants, per-band conditionals, and DBCC/path-specific branches make review and modification error-prone.
- Some helpers intentionally rewrite RF LUT contents and backup/restore register banks; partial failure could leave persistent miscalibration.

Study notes:
- Follow the exported entry points first: `rtw8852c_rck`, `rtw8852c_dack`, `rtw8852c_iqk`, `rtw8852c_rx_dck`, `rtw8852c_dpk`, `rtw8852c_tssi`.
- The file is organized by calibration domain rather than by call graph; reading per-domain top to bottom is easier than linear scanning.
- `rtw89_rfk_parser*()` calls hide much of the register scripting; this file provides sequencing and decision logic around those tables.
