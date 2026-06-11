# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop-eeprom.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-eeprom.c`
- Purpose: EEPROM access helpers for FlexCop devices, currently used mainly to validate/read MAC addresses with LRC checking.
- Important symbols: `calc_lrc`, `flexcop_eeprom_request`, `flexcop_eeprom_lrc_read`, exported `flexcop_eeprom_check_mac_addr`.
- Dependencies/integration: uses `fc->i2c_request` through adapter index 1, EEPROM chip address derivation from high address bits, and writes proposed MAC into `fc->dvb_adapter.proposed_mac`.
- Risks: most write/unlock helpers are disabled under `#if 0`, so only a narrow read path is active. Extended/EUI64 mode is visibly unsupported and returns `-EINVAL`.
- Study notes: EEPROM layout assumption is fixed: MAC is read from address `0x3f8`, 8 bytes including LRC, retried up to 4 times.
