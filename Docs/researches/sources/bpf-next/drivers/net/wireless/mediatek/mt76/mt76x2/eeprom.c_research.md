# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/eeprom.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/eeprom.c`
Purpose: MT76x2-specific EEPROM/OTP loading, calibration-data merge, MAC address extraction, RX gain decoding, and per-channel power/temperature data parsing. Important symbols: `mt76x2_eeprom_load`, `mt76x2_apply_cal_free_data`, `mt76x2_read_rx_gain`, `mt76x2_get_rate_power`, `mt76x2_get_power_info`, `mt76x2_get_temp_comp`, `mt76x2_eeprom_init`. Dependencies/integration: builds on generic x02 EEPROM helpers and feeds PHY/channel/power calibration logic for MT7612/MT7662. Risks/study notes: OTP merge is gated by DT property `mediatek,eeprom-merge-otp`, several fields use partial-byte semantics, and channel grouping drives both 5 GHz RX gain and power delta selection.
