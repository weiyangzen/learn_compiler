# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/pci_mcu.c

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/pci_mcu.c`
- Purpose: PCIe firmware loading and MCU initialization for MT76x0E.
- Important symbols: `mt76x0e_load_firmware`, `mt76x0e_mcu_init`, `MT_MCU_IVB_ADDR`.
- Dependencies: Linux firmware API, `mt76x02_fw_header` parsing from shared headers, MMIO copy helpers `mt76_wr_copy`, polling helpers, and PCIe-specific MCU bootstrap registers/semaphore.
- Integration role: uploads ILM/IVB/DLM images, triggers MCU start, installs `mt76_mcu_ops`, and marks the MCU as running for later PHY/RF command paths.
- Risks: file-size/header validation is minimal but exact; combo-chip path slices IVB out of ILM and uses a hardware semaphore that must always be released; startup is register/poll based and fragile.
- Study notes: this is the transport-specific boot path counterpart to the generic ConnAC firmware loaders in the other file set.
