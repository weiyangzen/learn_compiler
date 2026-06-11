# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/eeprom.c

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/eeprom.c`
- Purpose: EEPROM/efuse loading and calibration-data interpretation for MT76x0 devices.
- Important symbols: `mt76x0_eeprom_init`, `mt76x0_load_eeprom`, `mt76x0_check_eeprom`, `mt76x0_read_rx_gain`, `mt76x0_get_tx_power_per_rate`, `mt76x0_get_power_info`; helpers for chip capability, temperature offset, and frequency offset.
- Dependencies: shared `mt76x02` EEPROM and PHY helpers, MTD/OF/ethernet kernel APIs, `mt76x0.h`/`eeprom.h`, and raw EEPROM field macros from imported headers.
- Integration role: fills `dev->mphy` capabilities, MAC address, calibration offsets, per-rate power tables, and per-channel power limits used later by PHY/channel setup and registration.
- Risks: extensive dependence on raw EEPROM field validity checks and magic offsets; fallback behavior is heuristic; wrong EEPROM contents can silently degrade capability/power handling; several paths special-case MT7630 and TSSI-enabled devices.
- Study notes: the file converts opaque EEPROM blobs into driver state. Track three outputs: hardware caps, calibration offsets, and transmit power data.
