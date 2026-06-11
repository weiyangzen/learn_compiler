# Research: sources/bpf-next/drivers/irqchip/irq-sun4i.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sun4i.c`
Purpose: primary Allwinner A1X/Suniv interrupt controller driver that installs the CPU-level `handle_irq` callback. Important symbols are `struct sun4i_irq_chip_data`, the variant-specific enable/mask register offsets, `sun4i_handle_irq()`, and the simple linear irqdomain with 96 inputs. Dependencies are DT early init, ARM exception entry, and direct MMIO access. Integration role: init disables/unmasks/clears controller state, enables protection mode, creates the domain, and registers a top-level exception handler that repeatedly reads the vector register and dispatches child IRQs. Risks/study notes: IRQ 0 is special ENMI and the handler contains explicit logic to distinguish “real IRQ0” from “no IRQ/spurious”; the driver uses a global singleton and is not designed for multiple instances.
