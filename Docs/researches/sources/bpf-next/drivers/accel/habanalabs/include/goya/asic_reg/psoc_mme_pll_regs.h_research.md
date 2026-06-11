# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_mme_pll_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_mme_pll_regs.h`
- Auto-generated register offsets for the `PSOC_MME_PLL` instance.
- Important symbols mirror the PLL template exactly: core multiply/divide controls, lock/loss/reset signaling, divider programming/command/busy status, clock gating/relaxation, and reference stability measurement.
- Integration role: clocks the MME-related domain using the same software model as the other PSOC PLLs. Risk/study note: because this file is structurally identical to `psoc_emmc_pll_regs.h` and `psoc_pci_pll_regs.h`, the main hazard is selecting the wrong base when abstracting common PLL code.
