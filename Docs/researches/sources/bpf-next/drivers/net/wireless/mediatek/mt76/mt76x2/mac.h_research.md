# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mac.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mac.h`
Purpose: minimal MT76x2 MAC header declaring stop/resume helpers. Important symbols: `mt76x2_mac_stop`, inline `mt76x2_mac_resume`. Dependencies/integration: included by x2 core/PHY code where stop-resume is part of channel or reset sequencing. Risks/study notes: resume is intentionally just a register write; it assumes prior state programming already happened elsewhere.
