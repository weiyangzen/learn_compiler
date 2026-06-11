# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/pcic.h

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/pcic.h`
- Purpose: public declarations/constants for the common PCIe transport layer.
- Important symbols: IRQ index offsets (`ATH11K_PCI_IRQ_CE0_OFFSET`, `ATH11K_PCI_IRQ_DP_OFFSET`), wake CE index, PCI window register layout, `ATH11K_PCI_ACCESS_ALWAYS_OFF`.
- Dependencies: `core.h`.
- Integration role: consumed by PCI, MHI, and other transport-aware code to do register access, MSI lookup, IRQ management, and CE wake-special-case handling.
- Risks/study notes: constants here define the internal numbering scheme used across IRQ tables and MMIO window selection; incorrect updates would desynchronize several source files.
