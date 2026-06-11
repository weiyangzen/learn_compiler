# Research: sources/bpf-next/sound/soc/sof/amd/pci-acp63.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/pci-acp63.c`
- Purpose: PCI probe wrapper and static SOF descriptor for ACP6.3 devices.
- Important symbols: `acp63_chip_info`, `acp63_desc`, `acp63_pci_probe()`, PCI ID table/driver.
- Dependencies: shared AMD ops/module namespace, `sof_pci_probe/remove`, AMD machine config tables.
- Integration role: validates `pci->revision == ACP63_PCI_ID`, checks `snd_amd_acp_find_config()` flags, and hands control to generic SOF PCI probe with ACP6.3 descriptor.
- Risks/study notes: descriptor pins IPC3 only and default firmware/topology paths under `amd/sof` and `amd/sof-tplg`.
