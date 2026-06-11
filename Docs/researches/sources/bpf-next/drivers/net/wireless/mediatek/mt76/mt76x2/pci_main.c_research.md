# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci_main.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci_main.c`
Purpose: mac80211 ops implementation for MT76x2 PCIe runtime behavior. Important symbols: `mt76x2_start/stop`, `mt76x2e_set_channel`, `mt76x2_config`, `mt76x2_set_antenna`, and exported `mt76x2_ops`. Dependencies/integration: connects shared x02 helpers, x2 PHY start/channel code, watchdog/MAC work scheduling, and SAR/airtime/filter handling to mac80211. Risks/study notes: channel changes explicitly disable pre-TBTT and DFS tasklets around MAC stop/program/resume, power updates convert total to per-chain power, and `flush` is a stub.
