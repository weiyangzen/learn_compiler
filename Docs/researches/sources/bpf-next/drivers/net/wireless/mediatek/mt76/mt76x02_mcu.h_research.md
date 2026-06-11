# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mcu.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mcu.h`
Purpose: common MCU register definitions, command/function enums, firmware header structs, and API declarations. Important symbols: `MT_MCU_COM_REG*`, `enum mcu_cmd`, `enum mcu_power_mode`, `enum mcu_function`, `struct mt76x02_fw_header`, `struct mt76x02_patch_header`. Dependencies/integration: shared by mt76x0 and mt76x2 MCU loaders and command senders. Risks/study notes: firmware/patch header layout is reused directly when validating blobs; command values and memory map constants are firmware ABI and not merely software conventions.
