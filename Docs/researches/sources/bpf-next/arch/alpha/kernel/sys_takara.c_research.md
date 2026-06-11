# Research: sources/bpf-next/arch/alpha/kernel/sys_takara.c

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_takara.c`
- Purpose: Alpha machine-vector support for the Takara platform; wires IRQ controller behavior, PCI IRQ routing/swizzling, SRM-vs-native interrupt paths, and late PCI/Super-IO init into `takara_mv`.
- Important symbols/config: `cached_irq_mask[2]` stores disabled IRQ bits; `takara_update_irq_hw()` programs IRQ mask registers at `0x500/0x510`; `takara_irq_type` provides level-triggered IRQ ops for IRQs `16..127`; `takara_map_irq[_srm]()` and `takara_swizzle()` implement platform-specific PCI line mapping; `alpha_using_srm` switches between firmware and native behavior.
- Dependencies/integration/risk: depends on Alpha machvec/pci/irq glue (`irq_impl.h`, `pci_impl.h`, `machvec_impl.h`), CIA core init, and `pc873xx_*`; risk areas are hard-coded IO-port semantics, warning-only unsupported bridge swizzles, and split SRM/native routing tables that can diverge.
