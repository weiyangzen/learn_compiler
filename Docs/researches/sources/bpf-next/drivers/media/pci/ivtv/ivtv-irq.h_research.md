# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-irq.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-irq.h`
- Purpose: interrupt bit definitions and exported IRQ/DMA helper declarations.
- Important symbols: IRQ bit masks like `IVTV_IRQ_ENC_START_CAP`, `IVTV_IRQ_DMA_READ`, `IVTV_IRQ_DEC_VSYNC`; preset masks `IVTV_IRQ_MASK_INIT`, `IVTV_IRQ_MASK_CAPTURE`, `IVTV_IRQ_MASK_DECODE`.
- Dependencies: shared by stream startup, mailbox/event setup, and IRQ logic.
- Integration role: defines the ABI between firmware event notification, interrupt masking, and handler code.
- Risks: correctness depends on the bit assignments exactly matching hardware/firmware.
- Study notes: use this header while reading `ivtv-streams.c` to see which interrupts get enabled for each mode.
