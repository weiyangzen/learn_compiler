# Research: sources/bpf-next/drivers/iio/adc/sophgo-cv1800b-adc.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/sophgo-cv1800b-adc.c`
- Purpose: Sophgo CV1800B SAR ADC driver for 3 direct-read voltage channels, with either interrupt-driven or polling completion.
- Important symbols/config: `CV1800B_ADC_CYC_SET_REG` encodes startup/sample/clock-div/compare cycles, and probe programs a fixed default (`15/15/1/15`). `cv1800b_adc_wait()` falls back to busy polling when no IRQ is available.
- Dependencies/integration: platform MMIO, optional IRQ, enabled clock, completion + mutex for serialized conversions, and IIO direct mode.
- Risks: sample-frequency reporting is derived from cycle register contents and clock rate, but there is no writable ABI to change those timings. IRQ mode only initializes `completion` when `irq > 0`; `irq == 0` follows the polling path, so correctness depends on the platform IRQ API convention.
- Study notes: each measurement hard-resets `ADC_CTRL` to 0 before selecting a channel and enabling the ADC, so the driver treats the controller as strictly one-shot.
