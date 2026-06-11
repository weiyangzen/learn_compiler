# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mcu.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mcu.h`
Purpose: MT76x2-specific MCU memory-map/calibration enums and helper declarations. Important symbols: ROM/DLM offsets, `enum mcu_calibration`, `enum mt76x2_mcu_cr_mode`, `struct mt76x2_tssi_comp`. Dependencies/integration: shared by x2 MCU loader and PHY calibration paths. Risks/study notes: calibration IDs are firmware ABI, not software-local enums; later code assumes these numeric commands match firmware behavior exactly.
