# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_com.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_com.c`
Core shared HAL helpers for `rtl8723bs`: allocates/frees `hal_com_data`, resolves channel plans, maps software rates to descriptor rates, configures SDIO/USB queue-to-pipe routing, exposes generic HW/ODM getters/setters, parses C2H events, computes per-station RA masks, and applies RF gain offset from EEPROM. Key symbols are `rtw_hal_data_init`, `hal_com_config_channel_plan`, `MRateToHwRate`/`HwRateToMRate`, `Hal_MappingOutPipe`, `SetHwReg`/`GetHwReg`, `GetHalDefVar`, `SetHalODMVar`, and `rtw_bb_rf_gain_offset`. It depends on `drv_types.h`, ODM types, register accessors like `rtw_read8`/`rtw_write8`, and many macros from the Realtek HAL headers. Integration-wise this is the glue layer used by chip-specific code and `hal_intf.c`. Risks/study notes: many switch tables silently default, `dump_chip_info()` only formats and does not emit, `GetU1ByteIntegerFromStringInDecimal()` has no overflow guard, and `phy_get_tx_pwr_lmt`-adjacent state here relies heavily on correct `hal_com_data` initialization.
