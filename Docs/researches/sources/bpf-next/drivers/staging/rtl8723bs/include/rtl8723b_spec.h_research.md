# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_spec.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_spec.h`
- Purpose/role: 8723B register map and interrupt-bit definitions. It names MAC/PCIe/SDIO register offsets (`REG_HIMR0_8723B`, `REG_RXDMA_CONTROL_8723B`, `REG_PCIE_HRPWM_8723B`, etc.), queue/register feature bits, efuse offsets, and IMR/ISR mask bits.
- Risks/study: this is raw hardware specification encoded as macros, so wrong edits become silent register corruption. Use it as the authoritative namespace for MMIO/SDIO register access, especially in power/interrupt paths.
