# Research: sources/bpf-next/drivers/iio/dac/stm32-dac-core.c

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/stm32-dac-core.c`
- Purpose: shared STM32 DAC core driver that owns the common MMIO block, clocks, reference regulator, optional reset, runtime PM, and child-device population.
- Important symbols/config: `struct stm32_dac_priv`, `stm32_dac_core_hw_start()/hw_stop()`, optional H7 `HFSEL` handling via `stm32_dac_cfg`, and `of_platform_populate()` for per-channel child devices.
- Dependencies/integration/risk: depends on `stm32-dac-core.h`, MMIO regmap clock helper, reset control, regulators, runtime PM, and DT compatibles `st,stm32f4-dac-core` / `st,stm32h7-dac-core`. Study note: this file does not expose channels directly; it provides the shared power/regmap context consumed by `stm32-dac.c`.
