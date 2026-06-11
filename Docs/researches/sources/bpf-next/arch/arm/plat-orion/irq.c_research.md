# Research: sources/bpf-next/arch/arm/plat-orion/irq.c

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/irq.c`
Purpose: installs the primary Orion interrupt controller as a generic 32-line level-triggered IRQ chip.

Important symbols/configuration: `orion_irq_init()` masks all interrupts, allocates a generic chip named `"orion_irq"`, and wires `irq_gc_mask_clr_bit` / `irq_gc_mask_set_bit` as mask/unmask operations.

Dependencies: generic IRQ chip APIs, MMIO `writel`, and platform header `plat/irq.h`.

Integration role: this is the root interrupt-controller setup that machine code invokes before secondary blocks such as GPIO chained IRQs.

Risks: no domain creation or DT translation shown here; it assumes a legacy IRQ-numbering model starting at `irq_start`. Allocation failures are not checked.

Study notes: intentionally minimal compared with `gpio.c`; the GPIO driver builds a secondary IRQ domain on top of this simpler primary controller.
