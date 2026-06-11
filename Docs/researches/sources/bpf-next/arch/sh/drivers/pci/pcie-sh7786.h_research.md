# Research: sources/bpf-next/arch/sh/drivers/pci/pcie-sh7786.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/pcie-sh7786.h`
Purpose: exhaustive SH7786 PCIe register/bitfield map plus `pci_{read,write}_reg()` helpers. Key symbols: config/PHY/interrupt/window register macros, bit masks like `MASK_INT_TX_CTRL`, `PCIEDLINTENR_DLL_ACT_ENABLE`, `PCI_REG(x)`. Integration role: hardware contract for both PCIe config ops and controller bring-up. Study note: this file encodes most controller ABI details; many macros are revision-annotated comments rather than abstracted helpers.
