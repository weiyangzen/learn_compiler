# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_dvb.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_dvb.h`
- **Purpose/integration:** Exposes frontend power/reset helpers, DVB init/exit entrypoints, and the simple `enum mantis_power`.
- **Risks/study notes:** Header is straightforward; useful mainly as the interface boundary between generic core code and board/frontend code.
