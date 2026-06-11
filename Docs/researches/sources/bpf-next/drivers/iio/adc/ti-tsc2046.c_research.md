# Research: sources/bpf-next/drivers/iio/adc/ti-tsc2046.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-tsc2046.c`
- Purpose: SPI IIO ADC driver for the ADC block inside the TSC2046 touchscreen controller, built around triggered multi-channel sampling with per-channel settling-time and oversampling controls.
- Important symbols/config: `tsc2046_adc_atom` models one command/data SPI sample; `ch_cfg[]` comes from child fwnodes (`reg`, optional `settling-time-us`, optional `oversampling-ratio`); the internal state machine (`TSC2046_STATE_*`) and hrtimer turn the touchscreen-style PENIRQ into a rate-limited reusable IIO trigger.
- Data/control flow: per-channel command groups are precomputed in `update_scan_mode()` based on settling and oversampling, packed into one big SPI transfer, then averaged in `tsc2046_adc_get_val()`; direct reads allocate temporary per-read buffers and do the same averaging logic for one channel.
- Dependencies/integration: SPI, optional external `vref` regulator or internal 2.5 V reference, threaded IIO trigger/buffer infrastructure, IRQ, hrtimer, and DT child nodes for analog tuning.
- Risks: buffer sizing can exceed `PAGE_SIZE` if SPI speed is low or settling/oversampling is large; the IRQ/trigger state machine is subtle and tied to the electrical behavior of PENIRQ/X+ rather than a clean data-ready line; scan interval warnings are advisory only.
- Study notes: this file is less about a basic ADC and more about adapting a touchscreen controller’s mixed analog/IRQ behavior into a buffered ADC interface.
