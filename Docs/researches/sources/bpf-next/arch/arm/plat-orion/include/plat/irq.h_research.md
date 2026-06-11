# Research: sources/bpf-next/arch/arm/plat-orion/include/plat/irq.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/include/plat/irq.h`
Purpose: minimal public declaration for Orion primary IRQ controller initialization.

Important symbols/configuration: `orion_irq_init(unsigned int irq_start, void __iomem *maskaddr)`.

Dependencies: generic IRQ infrastructure in the implementation.

Integration role: machine init code passes the first Linux IRQ number and the mask register MMIO address to install the 32-line Orion interrupt chip.

Risks: very small API with no error return, so failures in the lower-level setup path are not surfaced to callers.

Study notes: pair this with `irq.c`; the header intentionally hides the generic-chip implementation details.
