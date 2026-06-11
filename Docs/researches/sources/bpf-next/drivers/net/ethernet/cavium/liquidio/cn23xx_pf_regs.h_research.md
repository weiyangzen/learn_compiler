# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_regs.h

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_regs.h`
- Purpose: CN23xx PF register map and bitfield definitions for PCI config, SLI queues, mailboxes, interrupts, BAR1 windows, DPI, and reset blocks.
- Important symbols: queue-register address macros (`CN23XX_SLI_IQ_*`, `CN23XX_SLI_OQ_*`), packet control masks, mailbox offsets, interrupt masks (`CN23XX_INTR_*`), BAR1 index macros, and reset/DPI absolute addresses.
- Dependencies: consumed directly by CN23xx PF backend; many macros depend on core kernel `BIT/BIT_ULL`.
- Integration role: acts as the hardware ABI layer between PF code and device MMIO/config space.
- Risks: correctness depends entirely on these constants. There is an apparent typo in `CN23XX_INTR_PCIE_DATA`, which references `CN23XX_INTR_PKT_DAT` instead of `CN23XX_INTR_PKT_DATA`; if compiled as-is, this would break. The header mixes BAR-relative offsets and absolute core addresses, so callers must know which access path they are using.
- Study notes: separate the register groups mentally: PCI config, BAR0 SLI queues, mailbox, interrupt summary/enable, BAR1 translation, DPI, and RST.
