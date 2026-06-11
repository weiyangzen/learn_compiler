# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_eeprom.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_eeprom.h`
- Purpose/role: EEPROM/efuse persistent-data definitions. It provides EEPROM opcodes, customer IDs, and `struct eeprom_priv`, which stores MAC address, channel plan, customer ID, raw EEPROM shadow, voltage/RF gain settings, and SDIO CIS/OCR data.
- Risks/study: many fields reflect boot-time hardware identity and calibration, so this struct is effectively shared state across HAL, regulatory, and netdev setup. Customer-ID translation logic likely lives elsewhere; avoid changing enum values unless all mapping code is audited.
