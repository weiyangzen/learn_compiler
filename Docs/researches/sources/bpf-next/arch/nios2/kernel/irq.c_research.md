# Research: sources/bpf-next/arch/nios2/kernel/irq.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/irq.c`
Purpose: interrupt-controller glue for CPU interrupt lines. Important pieces are `do_IRQ()`, software-shadowed `ienable`, irq-chip mask/unmask methods using `WRCTL(CTL_IENABLE)`, linear irq-domain setup in `init_IRQ()`, and OF compatible matching. Integration role: maps raw CPU interrupt bits to Linux virqs; risk: only one CPU interrupt domain is assumed.
