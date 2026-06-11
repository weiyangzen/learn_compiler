# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/init.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/init.c`
Purpose: MT76x2 device bring-up and shared hardware initialization utilities. Important symbols: `mt76x2_set_sar_specs`, `mt76x2_reset_wlan`, `mt76_write_mac_initvals`, `mt76x2_init_txpower`; the initvals table seeds many MAC defaults copied from vendor code. Dependencies/integration: called from PCIe init and reused by runtime SAR updates; combines generic x02 PHY helpers with x2 EEPROM-derived limits. Risks/study notes: SAR conversion subtracts 6 dB for per-chain power on 2x2 hardware, WLAN reset sequencing toggles RF reset/clock bits precisely, and the opaque init register table is a high-value study target because later behavior assumes those defaults.
