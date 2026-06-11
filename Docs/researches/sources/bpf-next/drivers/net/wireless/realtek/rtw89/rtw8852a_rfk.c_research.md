# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk.c

Source group: `group-002901-a46e95381aea`
Grouped report: `Docs/researches/groups/group-002901-a46e95381aea_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk.c`
- Purpose: RTL8852A radio-frequency calibration engine. It implements RCK, DACK, IQK, RX DCK, DPK, TSSI setup/tracking, and scan-time TSSI handling, with extensive direct RF/BB register programming.
- Major subsystems:
  - Calibration path selection and state backup: `_kpath`, `_rfk_backup_*`, `_rfk_restore_*`, `_wait_rx_mode`.
  - DACK/ADDCK: `_addck*`, `_dack*`, `_dac_cal`, and diagnostic dump/reload logic preserve calibration outputs in `rtwdev->dack`.
  - IQK: `_iqk_*` family handles per-path/channel TX/RX IQ calibration, LOK, CFIR/FFT debug reads, DBCC vs non-DBCC paths, and result bookkeeping in `rtwdev->iqk`.
  - RX DCK: `_set_rx_dck`, `_rx_dck` perform AFE/RFC-based RX DC calibration with optional TSSI pause/resume.
  - DPK: `_dpk_*` family covers table selection, AGC search, sync/gain-loss checks, PA linearization state fill, reload/bypass decisions, and thermal tracking state in `rtwdev->dpk`.
  - TSSI: `_tssi_*` family programs thermal meter tables, DE offsets from EFUSE/trim, slope/gap/PAK tables, high-power tracking behavior, pre-TX measurement, scan-time averaging, and runtime tracking.
- Important integration symbols: exported wrappers `rtw8852a_rck`, `rtw8852a_dack`, `rtw8852a_iqk`, `rtw8852a_rx_dck`, `rtw8852a_dpk`, `rtw8852a_dpk_track`, `rtw8852a_tssi`, `rtw8852a_tssi_scan`, `rtw8852a_tssi_track`, `rtw8852a_wifi_scan_notify`.
- Dependencies: very heavy on `coex.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`, `rtw8852a.h`, `rtw8852a_rfk.h`, `rtw8852a_rfk_table.h`, `rtw8852a_table.h`; many flows notify BTC via `rtw89_btc_ntfy_wl_rfk`.
- Integration role: this is the calibration backend called from `rtw8852a.c` chip ops. It mutates persistent per-device calibration state and coordinates with scheduler stop/resume, BB resets, and TSSI/BT coexistence.
- Risks:
  - The file is extremely stateful: operations depend on saved RF/BB values, current channel context, TSSI mode, DBCC state, external FEM flags, and prior calibration outputs.
  - Polling/time-based waits (`read_poll_timeout_atomic`, `fsleep`, `mdelay`, `udelay`) imply tight hardware sequencing requirements and possible timeout paths.
  - Many routines assume exact register table semantics from `*_rfk_table.h`; table or register drift would invalidate the procedural logic.
  - Debug helpers expose many internal checkpoints, which is good for bring-up but also signals that failures are expected to be subtle and hardware-specific.
- Study notes:
  - Start from the exported wrapper functions at the bottom, then map inward to `_dpk`, `_iqk`, `_rx_dck`, and `_tssi`.
  - For TSSI, the most useful reading path is EFUSE/trim group selection, `_tssi_set_efuse_to_de`, then `_tssi_track`.
  - For DPK/IQK, focus on backup/restore boundaries and the one-shot trigger functions; those are the orchestration choke points.
