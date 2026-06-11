# Research: sources/bpf-next/arch/arm64/include/asm/pci.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/pci.h`
- Purpose: arm64 PCI arch wrapper.
- Key symbols/config: sets `PCIBIOS_MIN_IO` to `0x1000`, `pcibios_assign_all_busses()` follows `PCI_REASSIGN_ALL_BUS`, and `arch_can_pci_mmap_wc()` returns 1.
- Integration/risk/study: depends on DMA and IO headers plus generic PCI; mostly policy constants, little logic.
