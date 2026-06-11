# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_ioc.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_ioc.h`
- **Purpose/integration:** Declares GPIO address aliases `GPIF_A00..A14`, the `mantis_stream_control` enum, and prototypes for MAC/GPIO/stream-control helpers.
- **Risks/study notes:** The `power`/`reset` fields in per-board `mantis_hwconfig` are expressed using these `GPIF_Axx` constants.
