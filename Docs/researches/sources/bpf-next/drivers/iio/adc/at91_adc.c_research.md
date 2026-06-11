# Research: sources/bpf-next/drivers/iio/adc/at91_adc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/at91_adc.c`
Purpose: older AT91 ADC driver family for `at91sam9260`, `at91sam9rl`, `at91sam9g45`, `at91sam9x5`, and `sama5d3`, supporting classic ADC reads, triggered capture, and touchscreen input-device integration.

Important symbols/configuration:
- Register definitions are flat macros, unlike the newer layout-struct approach.
- `struct at91_adc_caps` is the SoC capability table: register offsets, resolution, startup calculation, trigger list, touchscreen support, and TSMR presence.
- `at91_adc_channel_init()` builds IIO channels dynamically from DT bitmask `atmel,adc-channels-used`, reserving low channels for touchscreen if enabled.
- DT properties include `atmel,adc-use-external-triggers`, `atmel,adc-startup-time`, `atmel,adc-sample-hold-time`, `atmel,adc-vref`, optional `atmel,adc-use-res`, and touchscreen properties such as `atmel,adc-ts-wires` / `atmel,adc-ts-pressure-threshold`.

Dependencies and integration:
- Integrates with both IIO and input subsystems: ADC channels are exposed through IIO, touchscreen through `input_dev`.
- Uses `adc_clk` and `adc_op_clk`, IRQ handlers split between RL-style and 9x5-style touchscreen/ADC hardware.
- Triggered buffer support is disabled when touchscreen is enabled because both need trigger register ownership.

Risks:
- Dynamic channel creation plus touchscreen channel reservation makes ABI dependent on DT configuration rather than a fixed per-SoC table.
- Buffer enable allocates `st->buffer` in trigger state transitions rather than probe time, so repeated enable/disable cycles must remain balanced.
- Touchscreen and ADC triggering are mutually exclusive in this design; users expecting both simultaneously will not get it.
- Resume path only re-enables `clk`, not all ADC state from scratch, so correctness depends on hardware retention plus the initial mode register programming done in probe.

Study notes:
- Compare with `at91-sama5d2_adc.c`: same vendor family, but this file reflects an older architecture and more input-subsystem coupling.
- Key flow points: `at91_adc_probe()`, `at91_adc_trigger_init()`, `at91_adc_read_raw()`, `at91_adc_9x5_interrupt()` / `at91_adc_rl_interrupt()`.
