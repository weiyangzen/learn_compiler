# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-ic.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-ic.c`
- Purpose: interrupt-controller driver for the DC block, mapping internal user interrupts into Linux IRQs via a chained handler and generic IRQ chip.
- Important symbols: `IRQ_COUNT`, `IRQ_RESERVED`, `dc_ic_irq_handler()`, IRQ domain/chip setup in `dc_ic_probe()`, runtime PM callbacks.
- Dependencies: irqdomain/generic-chip APIs, regmap, AXI clock, platform IRQ mapping, PM runtime.
- Integration role: establishes the internal interrupt fan-out used by other DC components’ named IRQs.
- Risks: only one reserved IRQ is skipped; masking/clearing is done in bulk at probe; chained handler checks a single bit per parent IRQ entry and depends on `irq_of_parse_and_map()` ordering.
- Study notes: all interrupts are switched into “user mode” via `USERINTERRUPTMASK`, then exposed through a linear domain of 49 slots.
