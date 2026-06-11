# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_eeprom.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_eeprom.c`
Purpose: generic efuse/EEPROM accessors and basic capability extraction. Important symbols: `mt76x02_efuse_read`, `mt76x02_get_efuse_data`, `mt76x02_eeprom_parse_hw_cap`, `mt76x02_ext_pa_enabled`, `mt76x02_get_rx_gain`, `mt76x02_get_lna_gain`. Dependencies/integration: reads `MT_EFUSE_*` registers, uses unaligned helpers, and fills calibration/capability data later consumed by family-specific PHY/power code. Risks/study notes: efuse reads are 16-byte granular and timeout-sensitive, invalid fields are normalized conservatively, and board-type parsing only distinguishes 2 GHz / 5 GHz / dual-band from EEPROM bits.
