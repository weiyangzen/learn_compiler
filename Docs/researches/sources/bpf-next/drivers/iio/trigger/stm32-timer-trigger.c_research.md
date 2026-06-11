# Research: sources/bpf-next/drivers/iio/trigger/stm32-timer-trigger.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/trigger/stm32-timer-trigger.c`
- **Purpose:** Full STM32 timer-trigger driver: exposes timer TRGO/TRGO2/channel outputs as IIO triggers and, for some instances, exposes the timer counter via the deprecated IIO count interface.
- **Key symbols:** `triggers_table` and SoC-specific `valids_table`; `stm32_timer_start()/stop()` program PSC/ARR/master mode for periodic triggers; sysfs attrs `sampling_frequency`, `master_mode`, and `master_mode_available`; `stm32_counter_*()` implement count/raw/enable/scale access; `is_stm32_timer_trigger()` is exported for cross-driver validation.
- **Dependencies:** Parent STM32 timers MFD (`regmap`, `clk`, `max_arr`), IIO trigger core, IIO enum/ext-info helpers, OF match data.
- **Integration role:** Probe selects trigger/counter behavior by timer index (`reg`) and SoC config, registers all applicable trigger names, and optionally registers an IIO count device that can validate upstream trigger selection.
- **Risks / study notes:** Clock ownership is shared between trigger generation and counter modes through `priv->enabled`, so state transitions are subtle. TRGO2 availability is detected by write-readback probing of `TIM_CR2_MMS2`. MP25 intentionally suppresses the IIO counter-validation path even though trigger names are still registered.
