# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_def.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_def.c`
- Purpose: default/full EEPROM backend for classic AR5416/AR9280-family devices, including 2 GHz and 5 GHz modal data.
- Important symbols: fill/check/get helpers; open-loop calibration helpers `ath9k_get_txgain_index` and `ath9k_olc_get_pdadcs`; gain-boundary adjustment helpers `ath9k_change_gain_boundary_setting` and `ath9k_adjust_pdadc_values`; main programming functions `ath9k_hw_set_def_power_cal_table`, `ath9k_hw_set_def_power_per_rate_table`, `ath9k_hw_def_set_txpower`, `ath9k_hw_def_set_board_values`, `ath9k_hw_def_set_addac`; exported `eep_def_ops`.
- Dependencies: generic EEPROM math, `hw.h`, `ar9002_phy.h`, silicon revision macros, and a broad set of PHY/RF register definitions.
- Integration role: primary EEPROM implementation for non-4K/non-9287 pre-AR9300 chips; programs modal RF settings, per-rate powers, and optional ADDAC tables.
- Risks: band/modal index conventions are subtle; chain-offset remapping for mask `5` and many revision guards make this a high-regression area. `need_an_top2_fixup` and USB-specific `xpaBiasLvl` overrides show board-specific quirks.
- Study notes: this is the richest backend and the best place to study the full ath9k EEPROM-to-register flow.
