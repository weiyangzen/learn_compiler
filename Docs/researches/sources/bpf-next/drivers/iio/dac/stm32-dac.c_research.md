# Research: sources/bpf-next/drivers/iio/dac/stm32-dac.c

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/stm32-dac.c`
- Purpose: per-channel STM32 DAC IIO driver instantiated as DT child devices under the core driver, exposing a single DAC output per IIO device.
- Important symbols/config: runtime enable/disable via `stm32_dac_set_enable_state()`, RAW and SCALE handling against shared `regmap`, ext-info `powerdown`/`powerdown_mode`, and `stm32_dac_chan_of_init()` mapping child-node `reg` to channel 1 or 2.
- Dependencies/integration/risk: depends on `stm32-dac-core.h`, runtime PM from the core device, and child DT nodes compatible with `st,stm32-dac`. Risk: `stm32_dac_suspend()` returns `-EBUSY` if the channel is still enabled, so userspace must power down outputs before system suspend.
