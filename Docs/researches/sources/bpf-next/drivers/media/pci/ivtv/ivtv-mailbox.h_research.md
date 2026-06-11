# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-mailbox.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-mailbox.h`
- Purpose: mailbox constants and function declarations.
- Important symbols: `IVTV_MBOX_DMA_END`, `IVTV_MBOX_DMA`, plus prototypes for mailbox calls and cache invalidation.
- Dependencies: used by IRQ code to read DMA mailbox slots directly and by all control paths to issue firmware commands.
- Integration role: thin shared interface for the mailbox subsystem.
- Risks: mailbox indices are magic constants tied to firmware layout.
- Study notes: small header, but the `DMA`/`DMA_END` slot numbers matter in `ivtv-irq.c` and stream startup/shutdown code.
