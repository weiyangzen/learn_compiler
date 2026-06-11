# Research: sources/bpf-next/drivers/iio/adc/ti-ads1119.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads1119.c`
- Purpose: I2C IIO driver for ADS1119 with per-channel mux/gain/data-rate configuration, direct reads, offset calibration by shorted-input conversion, optional IRQ/triggered-buffer support, and runtime PM power-down.
- Important symbols/configuration: config register fields for mux/gain/data-rate/reference/conversion mode; `ads1119_channel_config` stores logical channel settings; channels are allocated from child firmware nodes using `single-channel` or `diff-channels`; `ads1119_single_conversion()` configures channel, sends `START_SYNC`, waits for DRDY via IRQ or polling, and reads `RDATA`.
- Dependencies: I2C SMBus byte/word ops, two supply rails (`avdd`, `dvdd`), optional external `vref`, optional reset GPIO, runtime PM, optional IRQ-backed IIO trigger.
- Integration role: configurable standalone ADC driver that builds its channel map from firmware rather than hard-coded tables.
- Risks: driver only supports a subset of differential mux combinations (`0-1`, `1-2`, `2-3`); buffered mode is one-hot only; cached config must stay coherent with manual debugfs writes; IRQ mode and polling mode have separate readiness paths that both need maintenance.
- Study notes: read `ads1119_alloc_and_config_channels()` first to understand how logical IIO channels map to hardware mux modes, then follow direct vs buffered conversion flows.
