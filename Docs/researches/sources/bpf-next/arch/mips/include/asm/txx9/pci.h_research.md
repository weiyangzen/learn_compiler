# Research: sources/bpf-next/arch/mips/include/asm/txx9/pci.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/txx9/pci.h`
- TXx9 PCI host-controller interface and policy definitions.
- Key symbols: `txx9_primary_pcic`, `txx9_alloc_pci_controller`, PCI clock/error option flags, `enum txx9_pci_err_action`, and optional board-specific `txx9_board_pcibios_setup`.
- Study note: combines host bridge resource setup with command-line/board policy hooks.
