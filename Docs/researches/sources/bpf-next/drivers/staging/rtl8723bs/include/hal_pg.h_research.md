# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_pg.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_pg.h`
- Purpose/role: EEPROM/efuse layout and TX power calibration constants for 8723B-class parts. Important items are `struct TxPowerInfo24G`, offsets like `EEPROM_TX_PWR_INX_8723B`, `EEPROM_MAC_ADDR_8723BS`, default thermal/crystal values, and RF/channel-group sizing macros.
- Risks/study: comments explicitly state `MAX_TX_COUNT` must remain `4` or efuse parsing breaks, so these constants are effectively ABI with the parser. Study this together with efuse parse routines in chip HAL headers before touching offsets or array sizes.
