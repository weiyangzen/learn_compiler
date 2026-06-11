# Research: sources/bpf-next/arch/mips/pci/pci-octeon.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-octeon.c`
Purpose: Cavium Octeon conventional PCI host implementation, including config-space encoding, BAR setup, DMA aperture choice, interrupt mapping, and platform-specific device tuning. Key symbols: `union octeon_pci_address`, `octeon_read_config/write_config`, `pcibios_plat_dev_init()`, `octeon_get_pci_interrupts()`, `octeon_pci_initialize()`, and `octeon_pci_setup()`. Dependencies: many Cavium CSR unions/helpers, board info, swiotlb, and shared Octeon DMA init. Integration role: initializes controller CSRs, decides between small/big BAR DMA model, maps BAR1 entries, registers controller, then exposes EDAC platform device. Risks/study notes: code is heavily model/board-conditional, includes performance/errata tuning, and assumes direct CSR programming; a notable bug exists in AER capability handling where `config` is reused when checking ECRC capability bits instead of `dconfig`.
