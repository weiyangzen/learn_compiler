# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_phy.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_phy.h`
Purpose: small PHY helper header providing RSSI gain thresholds by channel width and common PHY function prototypes. Important symbols: `mt76x02_get_rssi_gain_thresh`, `mt76x02_get_low_rssi_gain_thresh`, and declarations for TX power/rxpath/bandwidth helpers. Dependencies/integration: used by mt76x2 PHY logic to decide gain behavior and call shared programming routines. Risks/study notes: threshold values are policy constants; callers assume them as calibrated cutoffs for dynamic gain control.
