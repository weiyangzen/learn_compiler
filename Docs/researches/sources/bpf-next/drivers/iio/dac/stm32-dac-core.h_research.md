# Research: sources/bpf-next/drivers/iio/dac/stm32-dac-core.h

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/stm32-dac-core.h`
- Purpose: common register definitions and shared-state struct for STM32 DAC core/child drivers.
- Important symbols/config: register offsets (`STM32_DAC_CR`, `DHR12R1`, `DHR12R2`, `DOR1`, `DOR2`), enable bits `EN1/EN2`, H7 high-frequency bit `HFSEL`, and `struct stm32_dac_common`.
- Dependencies/integration/risk: header-level coupling between the core platform driver and the per-channel IIO driver; no logic here, but ABI assumptions such as register layout and 12-bit holding/output registers are centralized.
