# Research: sources/bpf-next/drivers/input/touchscreen/resistive-adc-touch.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/resistive-adc-touch.c`
- Purpose: generic resistive touchscreen frontend over IIO ADC channels, reporting single-touch X/Y and optional pressure.
- Key symbols/config: `grts_get_properties()` maps `io-channel-names` for `x`, `y`, `pressure` or `z1/z2`; `grts_cb()` converts samples and computes pressure from plate resistance when only `z1/z2` exist.
- Dependencies/integration: depends on IIO consumer callbacks (`iio_channel_get_all_cb`), touchscreen property parsing, platform/OF binding `"resistive-adc-touch"`, and standard single-touch input reporting.
- Risks/study notes: assumes at most four channels (`GRTS_MAX_CHANNELS`); pressure calculation is sensitive to `touchscreen-x-plate-ohms` and ADC scaling assumptions; no filtering beyond upstream IIO sampling.
