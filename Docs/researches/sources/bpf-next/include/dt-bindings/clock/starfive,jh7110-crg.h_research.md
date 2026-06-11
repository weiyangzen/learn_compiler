# Research: sources/bpf-next/include/dt-bindings/clock/starfive,jh7110-crg.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/starfive,jh7110-crg.h`
Purpose: StarFive JH7110 multi-CRG binding covering PLL, SYSCRG, AONCRG, STGCRG, ISPCRG, and VOUTCRG domains. Important symbols: each domain has its own `*_END` marker, and the SYS domain is especially broad, covering CPU/GPU/DDR/media/peripheral/audio trees. Dependencies/integration: provider identity matters because numbering restarts per CRG block; DTS consumers typically bind against separate CRG nodes. Risks/study: many clocks are finely split into APB/AHB/AXI/core/ref variants; study domain-local grouping rather than global numeric order.
