# Research: sources/bpf-next/drivers/ata/pata_buddha.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_buddha.c`
- Purpose/integration: PIO-only libata driver for Amiga Zorro Buddha, Catweasel, and X-Surf PATA boards, using legacy ATA SFF ops with board-specific MMIO layouts.
- Key symbols/config: `pata_buddha_data_xfer()` performs raw 16-bit PIO transfers including odd-byte handling; `pata_buddha_set_mode()` forces every device to `XFER_PIO_0` without reprogramming hardware; per-port `private_data` stores an IRQ latch address used by `pata_buddha_irq_check()` and optionally `pata_xsurf_irq_clear()`.
- Risks/study notes: X-Surf is manually probed from `late_initcall()` because normal modalias matching conflicts with `zorro8390`; resource acquisition for X-Surf’s second window ignores the failure body; no DMA or dynamic timing management exists.
