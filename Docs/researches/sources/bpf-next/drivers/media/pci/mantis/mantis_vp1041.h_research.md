# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_vp1041.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1041.h`
- **Purpose/integration:** Board and rebadged subsystem IDs (`SKYSTAR_HD2_10`, `_20`, `CINERGY_S2_PCI_HD`) plus exported `vp1041_config`.
- **Risks/study notes:** These constants are consumed directly by the PCI ID table in `mantis_cards.c`.
