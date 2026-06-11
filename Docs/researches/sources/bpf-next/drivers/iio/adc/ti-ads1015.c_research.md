# Research: sources/bpf-next/drivers/iio/adc/ti-ads1015.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads1015.c`
- Purpose: full-featured I2C IIO driver for ADS1015/ADS1115/TLA2024, supporting direct reads, one-hot buffered reads, comparator-backed threshold events, per-channel PGA/data-rate configuration, and runtime PM.
- Important symbols/configuration: chip tables define channel layouts, scale lists, data-rate lists, and comparator support; `ads1015_get_adc_result()` rewrites config register fields, waits conversion time when config changes, and reads conversion register; `channel_data[]` stores per-channel PGA and data-rate; `thresh_data[]` and comparator helpers implement IIO events; child firmware nodes may set `ti,gain` and `ti,datarate`.
- Dependencies: I2C regmap, runtime PM/autosuspend, IIO triggered buffer, IIO events, optional IRQ for ALERT/RDY comparator signaling.
- Integration role: one driver covers three related chips, with `tla2024` using a restricted writable-regmap table because comparator/threshold registers are unavailable.
- Risks: only one event channel can be active at a time; direct reads are blocked while another event channel owns the comparator; continuous-conversion plus `conv_invalid` timing logic is subtle and easy to break; buffer mode requires one-hot scan masks.
- Study notes: the most important pieces are `ads1015_get_adc_result()`, event enable/disable paths, and the PM transition between continuous and single-shot modes.
