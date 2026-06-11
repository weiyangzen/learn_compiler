# Research: sources/bpf-next/arch/mips/pci/fixup-sb1250.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-sb1250.c`
- Purpose: SiByte BCM1250-family PCI/HT bridge quirks.
- Key symbols/config: `quirk_sb1250_pci()` and `quirk_sp1011()` set finite TRDY timeouts; `quirk_sb1250_ht()` rewrites the HT bridge class; `quirk_sb1250_pci_dac()` walks the bus and disables DAC except on the HT subtree tracked by `sb1250_bus_dma_limit_exclude`.
- Dependencies/integration: uses PCI fixup framework plus `pci_walk_bus()` and DMA limit assignment via `dev->dev.bus_dma_limit`.
- Risks/study notes: the DAC exclusion logic is topology-sensitive and assumes one relevant HT bridge discovery path. Good file to study for how platform fixups constrain DMA addressing.
