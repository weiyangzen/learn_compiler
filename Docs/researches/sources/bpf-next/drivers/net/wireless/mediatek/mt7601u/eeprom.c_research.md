# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/eeprom.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/eeprom.c`
- Purpose: reads and interprets MT7601U efuse/EEPROM contents into runtime calibration and regulatory state.
- Important symbols/integration: `mt7601u_efuse_read`, `mt7601u_efuse_physical_size_check`, `mt7601u_set_chip_cap`, `mt7601u_set_channel_power`, `mt7601u_config_tx_power_per_rate`, and `mt7601u_eeprom_init`; depends on efuse control registers, `eeprom.h` layouts, MAC register writers, and channel/power tables. Risks/study notes: invalid fields are common and normalized defensively, unsupported HW RF control is logged but not handled, and EEPROM contents directly program TX power tables.
