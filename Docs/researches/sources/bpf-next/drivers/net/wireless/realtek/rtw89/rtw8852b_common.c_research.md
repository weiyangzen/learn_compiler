# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_common.c

Source group: `group-002903-7e726c574696`
Grouped report: `Docs/researches/groups/group-002903-7e726c574696_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_common.c`
- Purpose: shared RTL8852B/8852BT implementation for efuse parsing, PHY capability parsing, channel/BW programming, TX power control, PMAC test-mode helpers, RX/TX path configuration, coexistence setup, and BB/RF enable/disable.
- Important symbols/configuration: `rtw8852bx_pmac_ht20_mcs7_tbl` and BTC pre-AGC tables; efuse/phycap parsers like `__rtw8852bx_read_efuse()` and `__rtw8852bx_read_phycap()`; channel helpers `__rtw8852bx_set_channel_mac()` and `__rtw8852bx_set_channel_bb()`; TX power pipeline `__rtw8852bx_set_txpwr()`, `__rtw8852bx_set_txpwr_ctrl()`, `__rtw8852bx_init_txpwr_unit()`; PMAC/TSSI backup helpers; coexistence entrypoints such as `__rtw8852bx_btc_init_cfg()` and `__rtw8852bx_btc_set_wl_rx_gain()`; exported singleton `rtw8852bx_info`.
- Dependencies: shared infrastructure from `coex.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`, `sar.h`, `util.h`, plus per-chip branching through `rtwdev->chip->chip_id`.
- Integration role: this file is the reusable implementation behind many ops that `rtw8852b.c` exposes through inline wrappers and chip ops. It is effectively the “common methods” layer for 8852B-class chips.
- Risks: hard-coded efuse/phycap offsets and many register magic values make this fragile to silicon revisions. Behavior often depends on runtime state such as `antenna_rx`, `dbcc_en`, `efuse_gain` validity, SAR, or chip ID, so hidden state coupling is high. Several helper paths silently default or skip work when calibration data is absent.
- Study notes: the most efficient reading path is from the bottom `rtw8852bx_info` table upward. That reveals which static helpers are externally relevant versus calibration/test scaffolding.
