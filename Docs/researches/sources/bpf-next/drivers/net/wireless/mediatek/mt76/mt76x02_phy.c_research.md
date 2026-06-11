# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_phy.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_phy.c`
Purpose: generic PHY helper routines for chain selection, TX DAC path, rate-power programming, bandwidth/band selection, VGA gain adjustment, and AGC initialization. Important symbols: `mt76x02_phy_set_rxpath`, `mt76x02_phy_set_txdac`, `mt76x02_phy_set_txpower`, `mt76x02_phy_set_bw`, `mt76x02_phy_set_band`, `mt76x02_phy_adjust_vga_gain`. Dependencies/integration: consumed by family PHY/channel code after EEPROM-derived calibration and rate-power tables are prepared. Risks/study notes: TX power register packing is highly positional, VGA adjustment uses false-CCA heuristics and can clamp at a “lowest gain” threshold, and chainmask semantics split RX and TX path bits.
