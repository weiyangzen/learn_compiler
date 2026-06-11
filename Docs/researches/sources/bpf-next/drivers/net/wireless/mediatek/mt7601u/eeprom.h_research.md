# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/eeprom.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/eeprom.h`
- Purpose: EEPROM field map, capability bit definitions, and parsed EEPROM data structures for MT7601U.
- Important symbols/integration: `enum mt76_eeprom_field`, NIC config masks, `struct mt7601u_eeprom_params`, per-rate power structs, and signed-6-bit conversion helpers `s6_validate/s6_to_int/int_to_s6`. Risks/study notes: this is the authoritative layout contract between raw efuse bytes and driver calibration logic.
