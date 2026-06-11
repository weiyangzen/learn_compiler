# Research: sources/bpf-next/arch/m68k/coldfire/intc-simr.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/intc-simr.c`
Interrupt-controller driver for SIMR/CIMR-style ColdFire parts (5208/5207/532x and related variants). Important pieces are controller selection across up to three units, external-edge-port handling through `irq2ebit()`, `intc_irq_startup()` setting ICR priority 5, and `init_IRQ()` masking all sources then attaching chip/handler pairs. Integration is another SoC-family IRQ backend; risks are heavy compile-time branching, special 520x external IRQ numbering, and fixed per-vector priority policy.
