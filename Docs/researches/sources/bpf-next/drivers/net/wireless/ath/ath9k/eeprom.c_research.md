# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom.c`
- Purpose: shared EEPROM/NVRAM helper layer used by all ath9k EEPROM backends.
- Important symbols: analog register helpers `ath9k_hw_analog_shift_regwrite/rmw`; interpolation helpers `ath9k_hw_interpolate`, `ath9k_hw_get_lower_upper_index`; storage readers `ath9k_hw_nvram_read*`; validation helpers `ath9k_hw_nvram_swap_data`, `*_validate_checksum`, `*_check_version`; power-table helpers like `ath9k_hw_fill_vpd_table`, `ath9k_hw_get_*target_powers`, `ath9k_hw_get_gain_boundaries_pdadcs`.
- Dependencies: `hw.h` macros and register accessors (`REG_*`, `AR_SREV_*`, `ath9k_hw_common`, `ath_dbg/err/info`), plus EEPROM ops selected via `ah->eep_ops`.
- Integration role: common math, endianness handling, bus-backed EEPROM reads, and calibration-table construction that backend files (`eeprom_def.c`, `eeprom_4k.c`, `eeprom_9287.c`) reuse.
- Risks: dense calibration logic is highly revision-dependent and uses a `void *` dataset cast to multiple struct layouts; `ath9k_hw_get_gain_boundaries_pdadcs` uses function-static buffers, so reentrancy/concurrency would be fragile if callers were not serialized.
- Study notes: `ath9k_hw_eeprom_init()` is the dispatch point selecting backend ops by silicon revision.
