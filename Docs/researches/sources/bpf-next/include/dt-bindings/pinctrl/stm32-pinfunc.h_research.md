# Research: sources/bpf-next/include/dt-bindings/pinctrl/stm32-pinfunc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/stm32-pinfunc.h`
Purpose: STM32 pin function encoding for DTS. Important symbols: mode enums `GPIO`, `AF0`..`AF15`, `ANALOG`, `RSVD`; helper macros `PIN_NO` and `STM32_PINMUX`; and package masks `STM32MP_PKG_*`. Dependencies: none. Integration: STM32 DTS packs port letter, line number, and mode into a single cell, and may gate pins by package variant. Risks/study: port letters are arithmetic on ASCII characters, so valid callers must pass literal `'A'`-style inputs.
