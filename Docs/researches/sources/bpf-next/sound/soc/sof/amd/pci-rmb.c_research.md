# Research: sources/bpf-next/sound/soc/sof/amd/pci-rmb.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/pci-rmb.c`
- Purpose: PCI wrapper and SOF descriptor for Rembrandt ACP.
- Important symbols: `rembrandt_chip_info`, `rembrandt_desc`, `acp_pci_rmb_probe()`.
- Dependencies: generic SOF PCI layer, AMD machine config tables.
- Integration role: revision-gates to `ACP_RMB_PCI_ID`, checks board config flag, then uses `sof_rembrandt_ops`.
- Risks/study notes: chip descriptor is leaner than ACP63/70 and does not include SoundWire-specific fields here.
