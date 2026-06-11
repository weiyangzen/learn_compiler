# Research: sources/bpf-next/drivers/gpio/gpio-zevio.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-zevio.c`
- Purpose: reverse-engineered GPIO controller driver for LSI ZEVIO SoCs.
- Important symbols/config: 32 GPIOs divided into four 8-pin sections with repeated register windows; direction bit meaning is inverted relative to many controllers (`I/O = 1/0`).
- Dependencies: platform MMIO, spinlock-protected register access, OF matching.
- Integration role: probe clones a template gpiochip, generates a label from firmware node, maps registers, registers the chip, then proactively masks all section interrupts.
- Risks/study notes: IRQ support is intentionally stubbed out (`to_irq()` returns `-ENXIO`) due to “weird lockups”; base is fixed at 0; the comments are the main hardware documentation, so this file is important for layout understanding.
