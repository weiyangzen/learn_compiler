# Research: sources/bpf-next/arch/powerpc/platforms/chrp/pci.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/pci.c`
Purpose: CHRP PCI host bridge discovery and per-machine PCI config-space access/fixups.

Important symbols/configuration: two `pci_ops` implementations (`gg2_pci_ops` for LongTrail VLSI GG2, `rtas_pci_ops` for firmware-mediated config), helper setups for Python, Pegasos2, and generic bridge enumeration in `chrp_find_bridges()`. Also includes device fixups for Winbond ATA and VIA IDE quirks.

Dependencies: OF tree, RTAS, indirect PCI helpers, Grackle/Python/Hydra support, PCI fixup framework, global `pci_dram_offset`.

Integration role: central PHB discovery for CHRP `define_machine`, mapping host-bridge models to config access methods and OF ranges.

Risks: many machine-model string heuristics (`IBM,LongTrail`, `MOT`, `Pegasos`) because OF properties are insufficient. Some mappings are hard-coded physical addresses. `setup_peg2()` intentionally keeps a root node reference comment-wise, but actual lifecycle is easy to misread.

Study notes: this file is the best source for CHRP machine taxonomy. Follow `chrp_find_bridges()` top-down; the fixups at the end encode board-specific firmware/device mismatches.
