# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_link.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_link.h`
- **Purpose/integration:** Shared CA/PCMCIA/HIF types. Defines smart-buffer states, `mantis_slot`, `mantis_ca`, CAM insertion states, and the public CA/HIF function prototypes used across `mantis_evm.c`, `mantis_pcmcia.c`, and `mantis_hif.c`.
- **Risks/study notes:** `mantis_ca` stores the waitqueues and work item that IRQ0/GPIF processing relies on; understanding CA behavior requires following this structure’s state fields (`hif_event`, `sbuf_status`, `slot_state`).
