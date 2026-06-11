# Research: sources/bpf-next/drivers/irqchip/irq-gic-common.h

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-common.h`
- Purpose: declarations and shared constants for GIC support code.
- Important symbols: `struct gic_quirk`, prototypes for quirk/config helpers, and redistributor flag macros like `RDIST_FLAGS_PROPBASE_NEEDS_FLUSHING`.
- Integration role: couples generic GIC support code with controller-specific implementations and MSI helpers.
- Study notes: the header exposes only low-level shared primitives; it does not define controller state itself.
