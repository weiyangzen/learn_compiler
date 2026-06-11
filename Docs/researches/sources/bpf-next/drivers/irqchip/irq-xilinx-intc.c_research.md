# Research: sources/bpf-next/drivers/irqchip/irq-xilinx-intc.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-xilinx-intc.c`
Purpose: Xilinx soft interrupt controller driver for XPS/OPB INTC, usable as a root controller or cascaded block. Important symbols are `struct xintc_irq_chip`, endian-aware MMIO helpers guarded by `xintc_is_be`, `intr_mask` selecting edge vs level lines, and handlers using the IVR register to fetch the next pending source. Dependencies are OF properties `xlnx,num-intr-inputs` and `xlnx,kind-of-intr`, one MMIO region, optional parent IRQ, and either default-domain or chained setup. Integration role: init disables/acks interrupts, enables master mode, auto-detects big-endian register access by round-tripping `MER`, builds a linear domain, and dispatches via IVR until spurious. Risks/study notes: mixed edge/level behavior is encoded as a bitmask property; primary mode sets both default domain and architecture `handle_irq`.
