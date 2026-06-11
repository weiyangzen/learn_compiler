# Research: sources/bpf-next/drivers/pwm/pwm-stm32.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-stm32.c`
- Purpose: full-featured STM32 timer PWM driver using the newer waveform-based PWM core API, with optional DMA-assisted capture and complementary output handling.
- Key pieces: `stm32_pwm_waveform` encapsulates `CCER/PSC/ARR/CCR`; `round_waveform_tohw()` and `round_waveform_fromhw()` translate between Linux waveform abstractions and timer registers, including duty offset by flipping polarity when offset+duty would overrun the period.
- Behavior/integration: `write_waveform()` enforces shared `PSC/ARR` when other channels are active, configures preload/output mode/BDTR, triggers update generation, and disables the whole controller when the last channel goes idle; capture path configures PWM-input mode and uses `stm32_timers_dma_burst_read()` to collect timestamp pairs.
- Risks/study notes: this driver is much richer than basic `.apply()` implementations, so the shared-timer and DMA assumptions matter; break-input DT parsing and complementary-output detection are hardware-capability gates worth studying carefully.
