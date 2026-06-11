# Research: sources/bpf-next/sound/soc/atmel/atmel-pdmic.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel-pdmic.c`
Purpose: self-contained PDM microphone capture driver with DT-based mic constraints, DMAengine PCM, software gain/filter controls, and a dummy-codec sound card. Important symbols are the DT parser, huge `mic_gain_table`, `atmel_pdmic_cpu_dai_hw_params()` clock/prescaler calculation, overrun ISR, and `atmel_pdmic_get_sample_rate()` which derives supported rates from clock rates and mic min/max frequency; dependencies are regmap, clocks, IRQs, DMAengine PCM, and `atmel-pdmic.h`. Risks/study notes: probe mutates the global static `atmel_pdmic_cpu_dai.capture.rate_min/rate_max`, so multi-instance behavior would share mutable limits.
