# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mt76x2u.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mt76x2u.h`
Purpose: MT76x2 USB-specific shared declarations and constants. Important symbols: `MT_USB_AGGR_SIZE_LIMIT`, `MT_USB_AGGR_TIMEOUT`, queue/MCU/mac reset prototypes, and `mt76x2u_ops`. Dependencies/integration: consumed by x2 USB files outside/inside this subset and complements the generic `mt76x02_usb.h` layer. Risks/study notes: the constants show USB RX/TX aggregation tuning is family-specific even when transport helpers are shared.
