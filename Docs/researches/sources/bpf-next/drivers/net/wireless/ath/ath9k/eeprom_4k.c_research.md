# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_4k.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom_4k.c`
- Purpose: EEPROM backend for AR5416 4K-style single-chain devices.
- Important symbols: `SIZE_EEPROM_4K`; fill paths `__ath9k_hw_4k_fill_eeprom` and USB variant; validators `ath9k_hw_4k_check_eeprom`; backend queries `ath9k_hw_4k_get_eeprom`; power programming via `ath9k_hw_set_4k_power_cal_table`, `ath9k_hw_set_4k_power_per_rate_table`, `ath9k_hw_4k_set_txpower`; board programming via `ath9k_hw_4k_set_board_values`; exported ops `eep_4k_ops`.
- Dependencies: generic helpers from `eeprom.c`, hardware register macros from `hw.h`/`ar9002_phy.h`, USB-vs-non-USB bus type checks, and ath common logging.
- Integration role: plugs into `ah->eep_ops` for AR9285/AR9271-class parts, translating EEPROM content into PHY/RF register programming and per-rate TX power limits.
- Risks: heavy dependence on EEPROM minor revision branches and analog-shift writes; board-value programming contains many per-revision bias-field mappings that are easy to regress.
- Study notes: antenna diversity, PDADC tables, and BB desired-scale programming are the distinctive 4K-specific flows.
