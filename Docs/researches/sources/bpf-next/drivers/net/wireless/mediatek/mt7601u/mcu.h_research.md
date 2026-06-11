# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mcu.h

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mcu.h`
- Purpose: MCU-facing constants and public API for the MT7601U driver.
- Important symbols: register offsets like `MT_MCU_COM_REG0/1`; memory map bases `MT_MCU_MEMMAP_WLAN/BBP/RF`; command enums `enum mcu_cmd`, function selectors `enum mcu_function`, and calibration IDs `enum mcu_calibrate`.
- Dependencies/integration: consumed by `mcu.c` and `phy.c`; `INBAND_PACKET_MAX_LEN` constrains register-write batching in `mcu.c`.
- Risks/study notes: enum numeric values are ABI-like firmware contract points; changing them would silently break MCU protocol.
