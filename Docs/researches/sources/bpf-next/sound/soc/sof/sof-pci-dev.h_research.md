# Research: sources/bpf-next/sound/soc/sof/sof-pci-dev.h

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-pci-dev.h`
- Purpose: exported declarations for SOF PCI frontend helpers.
- Important symbols/config: exposes `sof_pci_pm` and the PCI probe/remove/shutdown entrypoints.
- Dependencies/integration/risks: intended for transport-specific wrapper drivers; all substantive logic is in `sof-pci-dev.c`.
