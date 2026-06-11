# Research: sources/bpf-next/include/dt-bindings/clock/g12a-aoclkc.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/g12a-aoclkc.h`
Purpose: AO-domain clock IDs for Meson G12A. Important symbols: AO AHB/UART/I2C/IR/SAR ADC/mailbox/M3/M4 clocks, 32K path, CEC path, and RTC osc input. Dependencies/integration: separate AO provider for low-power peripherals, distinct from main `g12a-clkc`. Risks/study notes: composite subclocks (`SEL`, `DIV`, functional output) are exposed individually; note the local numbering order puts `DIV` after `SEL` numerically.
