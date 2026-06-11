# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci_phy.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci_phy.c`
Purpose: MT76x2 PCIe PHY/channel-calibration implementation. Important symbols: `mt76x2_phy_set_channel`, `mt76x2_phy_calibrate`, `mt76x2_phy_start`, `mt76x2_phy_set_antenna`, `mt76x2_phy_channel_calibrate`, `mt76x2_phy_temp_compensate`. Dependencies/integration: combines generic x02 PHY helpers, x2 EEPROM/power data, and x2 MCU calibration/channel commands; invoked from start, channel-switch, and delayed calibration work. Risks/study notes: calibration flow branches on TSSI, DFS silence, band, and scan state; ext-CCA programming depends on bandwidth/group index; and many register writes are magic constants that deserve cross-checking against vendor docs if behavior changes.
