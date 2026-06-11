# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_9287.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_9287.c`
- Purpose: EEPROM backend for AR9287-format devices, including open-loop power control support.
- Important symbols: `SIZE_EEPROM_AR9287`; fill/check/get helpers; open-loop helpers `ar9287_eeprom_get_tx_gain_index` and `ar9287_eeprom_olpc_set_pdadcs`; TX power pipeline `ath9k_hw_set_ar9287_power_cal_table`, `ath9k_hw_set_ar9287_power_per_rate_table`, `ath9k_hw_ar9287_set_txpower`; board programming `ath9k_hw_ar9287_set_board_values`; exported `eep_ar9287_ops`.
- Dependencies: same generic EEPROM helpers plus AR9287-specific register fields in `ar9002_phy.h`; uses `EEP_OL_PWRCTRL` to switch between open-loop and closed-loop calibration behavior.
- Integration role: revision-specific implementation of `eeprom_ops` used when `ath9k_hw_eeprom_init()` selects AR9287 silicon.
- Risks: dual calibration modes materially change PDADC programming path; `pwrTableOffset` shifting mutates PDADC tables in place and is easy to mishandle.
- Study notes: unlike the 4K backend, this path supports two chains and mixes HTC/USB EEPROM start locations.
