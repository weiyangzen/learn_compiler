# Research: sources/bpf-next/include/dt-bindings/clock/stm32mp13-clks.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/stm32mp13-clks.h`
Purpose: STM32MP13 RCC binding constants, structurally similar to MP1 but with MP13-specific IP set and SCMI export list. Important symbols: explicit PCLK/CK_TIMG clocks, wide IP clock region, DDR block, and a dedicated `CK_SCMI_*` namespace. Dependencies/integration: used by native RCC drivers and SCMI-backed clock consumers. Risks/study: the macro `STM32MP1_LAST_CLK` is retained even though this is MP13; that is a naming quirk worth noting when reading generic helper code.
