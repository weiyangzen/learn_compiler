# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_vp1034.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1034.h`
- **Purpose/integration:** Exports board ID, config object, and the voltage callback prototype.
- **Risks/study notes:** This is the only visible board header that also exposes a board-specific frontend operation (`vp1034_set_voltage`).
