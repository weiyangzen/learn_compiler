# Research: sources/bpf-next/include/linux/mfd/imx25-tsadc.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/imx25-tsadc.h`
Purpose: register layout and bitfield definitions for the i.MX25 touchscreen ADC / queued ADC controller. Important symbols: `struct mx25_tsadc` with regmap, IRQ domain, and clock; top-level control/status offsets, queue register templates (`MX25_ADCQ_*`), TGCR/TGSR fields, FIFO extractors, queue control/status/interrupt masks, and per-item queue configuration encodings for touchscreen electrodes, AUX inputs, references, and sample timing. Dependencies/integration: intended for an MFD parent exporting touchscreen and ADC children sharing one hardware block. Risks/study notes: the queue configuration API is low-level and heavily bit-packed; many macros take already-domain-specific values (`NOS(x)` expects sample count, `ADCQ_ITEM(item, x)` expects nibble-sized encoded channels), so misuse can silently program invalid queues.
