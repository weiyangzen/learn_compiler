# Research: sources/bpf-next/drivers/gpio/gpio-ws16c48.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ws16c48.c`
- Purpose: ISA driver for the WinSystems WS16C48 48-line GPIO board using regmap and regmap-irq.
- Important symbols/config: paged register model (`POL_PAGE`, `ENAB_PAGE`, `INT_ID_PAGE`) selected through `WS16C48_PAGE_LOCK`; only first 24 lines support IRQs; gpiochip is built with `gpio-regmap`.
- Dependencies: ISA module-param device enumeration (`base[]`, `irq[]`), MMIO/I/O-port regmap, regmap IRQ chip callbacks for page switching and polarity/mask synchronization.
- Integration role: probe reserves I/O ports, creates regmap, initializes IRQ hardware state, registers a regmap IRQ chip, then registers a 48-line gpio-regmap controller whose IRQ domain comes from regmap-irq.
- Risks/study notes: IRQ handling correctness depends on the custom pre/post IRQ hooks holding the raw spinlock so page selection cannot race; only rising/falling single-edge polarity is directly programmable in `set_type_config`; no explicit both-edge emulation appears here despite `types_supported = IRQ_TYPE_EDGE_BOTH`.
