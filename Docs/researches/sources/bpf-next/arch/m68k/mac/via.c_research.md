# Research: sources/bpf-next/arch/m68k/mac/via.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/mac/via.c`
Large implementation of VIA/RBV support: register discovery, initialization, NuBus setup, IRQ dispatch, slot masking rules, L2 flush, and a VIA-based timer clocksource. Important globals are `via1`, `via2`, `rbv_present`, `via_alt_mapping`, `nubus_disabled`, and the generic register selectors `gIER/gIFR/gBufA/gBufB`; key entry points are `via_init`, `via_register_interrupts`, `via_irq_enable/disable`, and `via_init_clock`. This file is central to classic Mac interrupt/timer behavior; risks include many model-dependent register semantics and subtle clock/interrupt edge handling.
