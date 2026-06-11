# Research: sources/bpf-next/arch/mips/pci/pci-lantiq.h

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-lantiq.h`
Purpose: declaration header for Lantiq PCI config-space access. Key symbols: extern `ltq_pci_mapped_cfg`, `ltq_pci_read_config_dword()`, and `ltq_pci_write_config_dword()`. Dependencies: consumed by `pci-lantiq.c` and likely its config-access implementation elsewhere. Study note: interface is dword-named but signatures accept arbitrary `size`, so callers should treat it as generic config access.
