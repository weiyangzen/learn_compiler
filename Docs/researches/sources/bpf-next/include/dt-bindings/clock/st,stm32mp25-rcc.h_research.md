# Research: sources/bpf-next/include/dt-bindings/clock/st,stm32mp25-rcc.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/st,stm32mp25-rcc.h`
Purpose: STM32MP25 RCC binding, similar to MP21 but with more buses/peripherals and a defined `STM32MP25_LAST_CLK`. Important symbols: expanded GPIO/LPSRAM/PCIe/Ethernet-switch/video clocks, large `CK_KER_*` kernel-clock region, and a separate `CK_SCMI_*` namespace. Dependencies/integration: DT clock consumers, RCC provider driver, and firmware-facing SCMI bindings all depend on these exact IDs. Risks/study: `STM32MP25_LAST_CLK` is useful for bounds checks; gaps like missing `213` and the distinct SCMI numbering are deliberate ABI details.
