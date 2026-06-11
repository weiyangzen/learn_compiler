# Research: sources/bpf-next/sound/soc/atmel/atmel-classd.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel-classd.c`
Purpose: self-contained ASoC driver for the Atmel Class D amplifier, combining CPU DAI, DMAengine PCM, controls, and a dummy-codec card. Important symbols are DT parsing in `atmel_classd_dt_init()`, the playback-only DMA config, mixer controls/EQ enums, sample-rate-to-clock table, and the component probe that programs PWM/non-overlap bits; dependencies are clocks, regmap, DMAengine PCM, and dummy-codec ASoC wiring. Risks/study notes: `hw_params()` chooses the closest supported sample-rate profile instead of requiring an exact match, so the effective clocking policy is forgiving but opaque.
