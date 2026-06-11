# Research: sources/bpf-next/arch/mips/pci/pci-bcm1480ht.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/pci-bcm1480ht.c`
- Purpose: BCM1480 HyperTransport support exposed through the PCI subsystem.
- Key symbols/config: mirrors the BCM1480 PCI file but for HT spaces: `ht_cfg_space`, `ht_eoi_space`, `bcm1480ht_controller`, and `bcm1480ht_can_access()`. Controller index is forced to `1`.
- Dependencies/integration: maps HT config/IO/special spaces, marks the bus enabled unconditionally because firmware may leave paths uninitialized, and registers a separate `pci_controller`.
- Risks/study notes: despite PCI-like glue, semantics are HT-specific; `ht_eoi_space` exists because level-sensitive HT interrupts need explicit EOI via MMIO.
