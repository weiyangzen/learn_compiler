# Research: sources/bpf-next/drivers/ata/pata_gayle.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_gayle.c`
- Purpose/integration: PIO-only platform driver for the Amiga Gayle IDE controller, with separate port-op tables for A1200-style explicit IRQ acknowledgement and A4000-style simpler handling.
- Key symbols/config: `pata_gayle_data_xfer()` is a raw 16-bit transfer helper; `pata_gayle_set_mode()` forces all devices to PIO0; `pata_gayle_irq_check()` and `pata_gayle_irq_clear()` use an external IRQ port stored in `ap->private_data`; probe fills a fixed Amiga register layout from platform data.
- Risks/study notes: hardware differences are encoded entirely in platform data (`explicit_ack`, base, irqport) and two ops tables; no timing negotiation or DMA path exists; IRQ clear performs both status read and magic write.
