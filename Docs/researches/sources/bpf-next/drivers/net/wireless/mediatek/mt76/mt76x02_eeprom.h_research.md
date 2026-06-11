# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_eeprom.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_eeprom.h`
Purpose: EEPROM field map and decoding helpers for mt76x02 devices. Important symbols: `enum mt76x02_eeprom_field`, NIC config bitfields, efuse modes, board types, and helpers like `mt76x02_sign_extend_optional`, `mt76x02_rate_power_val`, `mt76x02_eeprom_get`. Dependencies/integration: consumed by generic EEPROM code and mt76x2 family EEPROM/power logic. Risks/study notes: offsets are hard-coded hardware layout, `mt76x02_eeprom_get` rejects odd offsets and out-of-range reads, and sign/validity helpers encode device-specific interpretation rules that downstream power math assumes.
