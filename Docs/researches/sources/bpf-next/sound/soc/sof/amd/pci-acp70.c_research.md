# Research: sources/bpf-next/sound/soc/sof/amd/pci-acp70.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/pci-acp70.c`
- Purpose: PCI wrapper and descriptor for ACP7.0/7.1/7.2 devices.
- Important symbols: `acp70_chip_info`, `acp70_desc`, `acp70_pci_probe()`.
- Dependencies: generic SOF PCI layer and AMD machine tables.
- Integration role: accepts three PCI revisions, selects ACP70 ops, and exposes SoundWire-related chip metadata (`ext_intr_stat1`, wake/error offsets, link count).
- Risks/study notes: same PCI device ID is shared; revision gate is the real platform selector.
