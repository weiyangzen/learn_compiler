# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.h`
- Purpose: declaration-only header for RTL8822C register/programming tables consumed elsewhere during MAC/BB/RF/power-calibration setup.
- Important symbols: `rtw8822c_mac_tbl`, `agc_tbl`, `bb_tbl`, per-path RF tables, TX power limit tables, DPK-related AFE/MAC-BB tables, and `array_mp_cal_init_tbl`.
- Dependencies: all symbols are `extern const struct rtw_table`; actual table contents live in other translation units and must match `struct rtw_table` layout from the driver core.
- Integration role: chip-specific init code can select these tables through `rtw_chip_info` without embedding large static arrays in operational code.
- Risks/study notes: this file gives names only; behavior depends entirely on unseen definitions and on correct pairing with RTL8822C hardware revisions.
