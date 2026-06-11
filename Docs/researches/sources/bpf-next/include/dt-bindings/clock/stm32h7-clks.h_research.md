# Research: sources/bpf-next/include/dt-bindings/clock/stm32h7-clks.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/stm32h7-clks.h`
Purpose: STM32H7 clock IDs partitioned by banks: SYS/core, oscillator, mclock, ODF, MCO, peripheral, and kernel. Important symbols: each bank has a base marker like `OSC_BANK`, `PERIF_BANK`, `KERN_BANK`; `STM32H7_MAX_CLKS` caps the namespace. Dependencies/integration: RCC/clock driver tables likely use the banked ranges directly for mux/source selection and enable lookup. Risks/study: bank marker constants share the same numeric value as the first member in that bank, so code must treat them as labels, not extra clocks.
