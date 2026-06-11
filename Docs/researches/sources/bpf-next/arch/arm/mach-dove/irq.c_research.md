# Research: sources/bpf-next/arch/arm/mach-dove/irq.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/irq.c`
- Purpose and role: legacy Dove IRQ controller and GPIO IRQ setup.
- Key symbols/config: `dove_legacy_handle_irq()`, `dove_init_irq()`, GPIO IRQ group arrays, and use of `orion_irq_init()` / `orion_gpio_init()`.
- Dependencies, risks, study notes: it manually reads low/high cause+mask registers and dispatches the highest set bit. This is legacy non-GIC interrupt handling tied to `bridge-regs.h`.
