# Research: sources/bpf-next/arch/mips/pci/pci-mt7620.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-mt7620.c`
Purpose: MediaTek/Ralink MT7620/MT7628 PCIe host controller platform driver. Key symbols: MMIO access helpers for bridge/PCIe blocks, PHY programming (`pcie_phy*`), config accessors `pci_config_read/write`, `mt7620_pci_probe()`, and `pcibios_map_irq()`. Dependencies: reset controller, OF resources, SoC sysc helpers, and generic `pci_load_of_ranges()`. Integration role: resets/enables PCIe, programs PHY differently by SoC variant, validates link-up, sets BAR/class/interrupt state, then registers a single `pci_controller`. Risks/study notes: many failures return `-1` instead of errno; extensive “voodoo from SDK driver” sequences are opaque; link absence powers the block back down and aborts enumeration.
