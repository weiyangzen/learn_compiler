# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_pci_pll_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_pci_pll_regs.h`
- Auto-generated register offsets for the `PSOC_PCI_PLL` instance.
- Important groups are the same PLL template: `NR/NF/OD/NB/CFG`, lock/loss/reset, divider factors and commands, clock gating, and reference/frequency monitoring.
- Integration role: dedicated PLL programming surface for the PCI-related clock domain. Risk/study note: same layout as the other PLL headers, so reuse is easy but mix-ups are equally easy; any shared helper should parameterize the base cleanly.
