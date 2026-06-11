# Research: sources/bpf-next/drivers/iio/trigger/stm32-lptimer-trigger.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/trigger/stm32-lptimer-trigger.c`
- **Purpose:** Registers STM32 low-power timer outputs/channels as IIO hardware triggers.
- **Key symbols:** `stm32_lptim_cfg` selects trigger-name tables per SoC family; `stm32_lptim_validate_device()` only accepts `INDIO_HARDWARE_TRIGGERED` consumers; `stm32_lptim_setup_trig()` allocates and registers each named trigger.
- **Dependencies:** STM32 LPTIM MFD bindings, OF match data, IIO trigger core.
- **Integration role:** Board DT supplies a `reg` index selecting which LPTIM instance’s trigger names should be exposed.
- **Risks / study notes:** This driver only registers triggers; it does not program timer behavior itself. Correct DT `reg` indexing is therefore critical, because it picks a row in the static trigger-name tables.
