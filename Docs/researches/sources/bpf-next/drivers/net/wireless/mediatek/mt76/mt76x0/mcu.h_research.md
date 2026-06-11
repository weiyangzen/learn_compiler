# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/mcu.h

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/mcu.h`
- Purpose: MT76x0-local MCU definitions layered on top of the generic `mt76x02_mcu` interface.
- Important symbols: MCU memory-map constants `MT_MCU_IVB_SIZE`, `MT_MCU_DLM_OFFSET`, RF MMIO window `MT_MCU_MEMMAP_RF`, `enum mcu_calibrate`, transport init prototypes `mt76x0e_mcu_init` / `mt76x0u_mcu_init`, and `mt76x0_firmware_running`.
- Dependencies: `../mt76x02_mcu.h` and device register macros.
- Integration role: gives bus-specific firmware loaders and PHY code a shared view of calibration opcodes and memory layout.
- Risks: calibration enum values are firmware ABI. The `mt76x0_firmware_running` check is a single-register convention.
- Study notes: the important part is the calibration opcode list; `phy.c` uses these values heavily via `mt76x02_mcu_calibrate`.
