# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mac.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mac.c`
Purpose: MT76x2-specific MAC stop helper. Important symbols: `mt76x2_mac_stop`; it disables EDCCA-related bits, stops MAC TX/RX, temporarily removes RTS retry limits, polls for idle, and optionally forces BBP toggles if stuck. Dependencies/integration: used during channel changes, stop paths, and reset/recovery flows. Risks/study notes: “force” mode pokes CORE registers directly, so callers must bracket it carefully around later resume/reinit steps.
