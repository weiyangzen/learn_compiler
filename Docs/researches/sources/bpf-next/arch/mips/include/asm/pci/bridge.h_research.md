# Research: sources/bpf-next/arch/mips/include/asm/pci/bridge.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/pci/bridge.h`
- Purpose: full register map and bit definitions for the SGI Bridge/XBridge PCI-GIO/Xtalk bridge ASIC, including config-space windows, ATE/DMA translation, interrupt routing, device windows, and controller wrapper state.
- Key symbols: `struct bridge_regs` is the ABI-critical MMIO layout; `mkate()`, `ATE_*`, `BRIDGE_*` offset macros, interrupt/status groups (`BRIDGE_ISR_*`, `BRIDGE_IMR_*`, `BRIDGE_IRR_*`), device config bits (`BRIDGE_DEV_*`), and `struct bridge_controller` define the software-facing contract.
- Dependencies/integration/risk: depends on `xwidget.h`, PCI core types, SN types, and raw MMIO helpers; used by low-level MIPS/SGI bridge drivers to program config cycles, DMA windows, and IRQs. Main risk is layout/offset drift or wrong bit use on hardware-facing fields; the file explicitly warns that offset macros should stay synchronized with `struct bridge_regs`.
