# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_regs.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_regs.h`
Purpose: comprehensive register and bitfield map for mt76x02 hardware. Important symbols: hundreds of `MT_*` offsets and masks covering DMA, MAC, BBP, DFS, WCID, key tables, protection, timers, LEDs, and power control, plus wire-format structs like `mt76_wcid_addr` and `mt76_wcid_key`. Dependencies/integration: foundational hardware ABI used by nearly every other file in the subset. Risks/study notes: duplicate/alias register names reflect chip-family overlap, and any consumer bug here becomes silent register corruption rather than a type error.
