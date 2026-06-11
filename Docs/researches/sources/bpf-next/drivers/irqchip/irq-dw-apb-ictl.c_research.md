# Research: sources/bpf-next/drivers/irqchip/irq-dw-apb-ictl.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-dw-apb-ictl.c`
- Purpose: Synopsys DesignWare APB interrupt controller driver usable either as a root controller or as a cascaded child.
- Important symbols: enable/mask/final-status register offsets, global `dw_apb_ictl_irq_domain`, and custom alloc ops when root.
- Probe logic: driver detects supported IRQ count by writing all ones into enable registers and reading back which bits exist; then it creates a linear domain sized to that synthesized width.
- Dispatch: both root and chained handlers iterate through 32-bit generic-chip slices, read `APB_INT_FINALSTATUS_L`, and dispatch set bits. Cascaded mode adds `gc->irq_base` to the bit number.
- Generic-chip setup: each slice points at its local MMIO window (`APB_INT_BASE_OFFSET` apart), uses mask-set semantics for masking, and optionally restores state on resume by rewriting enable and mask.
- Risks/study notes: root mode uses a custom domain allocator that simply maps generic chips; the handler reads only the low final-status offset from each slice because each `gc->reg_base` is pre-offset; resource reservation is manual and must be released on failure.
