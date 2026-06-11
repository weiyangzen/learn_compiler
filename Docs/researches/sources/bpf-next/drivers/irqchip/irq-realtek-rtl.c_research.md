# Research: sources/bpf-next/drivers/irqchip/irq-realtek-rtl.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-realtek-rtl.c`
- Purpose: Realtek cascaded interrupt controller driver that routes up to 32 SoC interrupt inputs onto a parent IRQ output.
- Important symbols: `write_irr()` handles the unusual inverted IRR register packing; `realtek_ictl_{mask,unmask}_irq()` serialize GIMR updates; `intc_map()` routes each mapped input to output line 0 by writing IRR value `1`; `realtek_irq_dispatch()` demuxes pending GISR bits under a chained parent IRQ.
- Dependencies/config: raw spinlock, OF ioremap, onecell irqdomain translation, optional fallback to MIPS CPU IRQ2 when DT has no parent interrupt.
- Integration role: clears all routing on init, creates a 32-line linear domain, and installs itself as a cascaded controller under a parent IRQ.
- Risks: routing policy is hardcoded to output line 0 for every mapped interrupt; driver assumes all known hardware uses the deprecated no-parent case with CPU IRQ2; only level handling is wired up.
- Study notes: the IRR encoding comment is essential; without it the `IRR_OFFSET/IRR_SHIFT` math looks backwards.
