# Research: sources/bpf-next/sound/soc/sof/amd/pci-vangogh.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/pci-vangogh.c`
- Purpose: PCI wrapper and descriptor for Vangogh ACP.
- Important symbols: `vangogh_chip_info` with `.name = "vangogh"`, `vangogh_desc`, `acp_pci_vgh_probe()`.
- Dependencies: SOF PCI layer and AMD Vangogh machine tables.
- Integration role: selects `sof_vangogh_ops`, which can override firmware loading and post-boot delay via DMI quirks.
- Risks/study notes: chip descriptor is minimal; quirk-sensitive behavior is deferred to `vangogh.c` and common probe code.
