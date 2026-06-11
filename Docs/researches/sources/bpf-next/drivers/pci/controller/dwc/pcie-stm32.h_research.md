# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32.h

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-stm32.h`
- Purpose: Shared STM32MP25 PCIe definitions for both RC and EP drivers.
- Important symbols/configuration: `to_stm32_pcie()` assumes `dev_get_drvdata((x)->dev)` returns the wrapper. `SYSCFG_PCIECR` is the syscfg register offset. `STM32MP25_PCIECR_TYPE_MASK`, `..._EP`, `..._RC`, and `..._LTSSM_EN` define the only mode/enable bits exposed here.
- Dependencies: Requires the wrapper struct name `stm32_pcie` in both C files and a syscfg regmap caller.
- Integration role: Centralizes shared mode-select and LTSSM bit definitions so RC and EP drivers program the same register consistently.
- Risks: Minimal, but the header has no include guard here because it is presumably kernel-internal and included once per TU.
- Study notes: This file is small but important because the STM32 drivers are mostly thin wrappers around these syscfg bits.
