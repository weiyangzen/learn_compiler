# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-mailbox.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-mailbox.h`
- Purpose: mailbox protocol declarations shared across firmware, IRQ, and stream-control code.
- Important symbols: `MAX_MB_ARGUMENTS`, processor IDs (`APU`, `CPU`, `EPU`, `HPU`), `struct cx18_mdl_ack`, and `struct cx18_mailbox` mirror firmware-facing mailbox layout.
- Integration role: defines the public API for synchronous calls (`cx18_api`, `cx18_vapi*`) and deferred IRQ command handling (`cx18_api_epu_cmd_irq`, `cx18_in_work_handler`).
- Risks/study notes: mailbox struct layout is hardware/firmware dictated, so field order and sizes are ABI-sensitive.
