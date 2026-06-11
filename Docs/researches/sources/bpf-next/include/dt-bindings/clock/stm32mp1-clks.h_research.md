# Research: sources/bpf-next/include/dt-bindings/clock/stm32mp1-clks.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/stm32mp1-clks.h`
Purpose: STM32MP1 full RCC and SCMI clock ABI. Important symbols: oscillator, bus, kernel, PLL/ODF, MCLK, timer-base, MCO, debug, DDR, and separate `CK_SCMI_*` IDs for secure/firmware-exposed clocks. Dependencies/integration: central DT contract for both native RCC consumers and firmware-routed consumers. Risks/study: numbering has intentional gaps and disjoint sections; `STM32MP1_LAST_CLK` is the bounds marker for the main namespace only.
