# Research: sources/bpf-next/arch/arc/kernel/intc-arcv2.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/intc-arcv2.c`
This file implements the ARCv2 in-core interrupt controller: early hardware setup in `arc_init_IRQ()`, mask/unmask/enable methods, IRQ domain mapping, and DT registration via `IRQCHIP_DECLARE`. It programs interrupt priorities, autosave policy, and distinguishes private per-CPU IRQs from externally routed ones when assigning handlers. Integration role is the root irqchip for ARCv2 cores. Risks: aux-register programming is per-core and hardware-specific; default priority assumptions and early masking of private lines must match platform expectations.
