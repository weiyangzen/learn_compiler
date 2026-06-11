# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/eeprom.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/eeprom.h`
Purpose: MT76x2-specific calibration/power metadata structures and inline capability checks. Important symbols: `enum mt76x2_cal_channel_group`, `struct mt76x2_tx_power_info`, `struct mt76x2_temp_comp`, `mt76x2_has_ext_lna`, `mt76x2_temp_tx_alc_enabled`, `mt76x2_tssi_enabled`. Dependencies/integration: included by x2 EEPROM/PHY/MCU code to interpret generic EEPROM data. Risks/study notes: the inlines encode important policy branches between TSSI and temperature-based ALC that affect later calibration flow.
