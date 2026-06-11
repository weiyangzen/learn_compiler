# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/p54spi_eeprom.h

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/p54spi_eeprom.h`
- Purpose: embeds a synthetic EEPROM/PDA blob (`p54spi_eeprom[]`) for p54 SPI hardware/firmware initialization. This is data-only, not parsed here.
- Important contents: PDA wrapper magic `0x47 0x4d 0x55 0xaa`, bogus MAC record, interface list, hardware platform ID, country list/default country, antenna gain, RSSI approximation, large PA calibration tables, output power limit table, IQ calibration table, terminating `PDR_END`.
- Dependencies/integration: relies on consumers elsewhere understanding PDR record layout, little-endian fields, and the specific custom record IDs (`0xb05d`, `0xbeef`, `0x1906` etc.).
- Risks: hard-coded binary tables are opaque and brittle; comments already note uncertainty around one custom block’s meaning. Any format mismatch, length mismatch, or wrong regulatory/calibration data would be hard to diagnose.
- Study notes: most of the file is channel-by-channel RF calibration for 2.4 GHz. This is effectively ABI/firmware contract material.
