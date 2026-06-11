# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/eeprom.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/eeprom.c`
Purpose: MT7996 EEPROM/efuse/default-bin loading and hardware-capability extraction.

Important symbols/configuration: `mt7996_check_eeprom()` validates chip ID; `mt7996_eeprom_name()` selects fallback blob by chip/FEM/variant; `mt7996_eeprom_load()` chooses flash/ext-eeprom/efuse/default-bin path and reads blocks through MCU; `mt7996_eeprom_parse_hw_cap()` derives path/rx-path/NSS/band support/chainmasks and copies MAC address; helper accessors compute target power, per-band rate delta, and background-radar availability.

Dependencies/integration: depends on firmware blobs, MCU EEPROM/config fetch helpers, chip-variant enums, and later PHY capability setup.

Risks/study notes: capability derivation is a merge of EEPROM defaults and MCU chip-config overrides, so final NSS/path/EHT state may differ from raw EEPROM. Fallback to default bin is intentional and common enough that `eeprom_mode` matters when debugging odd capabilities.
