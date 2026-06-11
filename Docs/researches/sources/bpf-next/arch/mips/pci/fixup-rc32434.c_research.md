# Research: sources/bpf-next/arch/mips/pci/fixup-rc32434.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-rc32434.c`
- Purpose: IRQ mapping and one early host-bridge fixup for RC32434.
- Key symbols/config: `irq_map[2][12]` maps bus/slot to IRQ groups; `rc32434_pci_early_fixup()` adjusts prefetch memory base/limit and cache line size for slot 6 on bus 0.
- Dependencies/integration: uses `DECLARE_PCI_FIXUP_HEADER(PCI_ANY_ID, PCI_ANY_ID, ...)`, so the fixup runs broadly but internally filters by slot/bus.
- Risks/study notes: broad fixup registration with narrow runtime condition is easy to overlook. IRQ result always adds `GROUP4_IRQ_BASE + 4`.
