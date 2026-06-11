# Research: sources/bpf-next/sound/soc/samsung/i2s.h

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/i2s.h`
Purpose: shared public constants for Samsung I2S machine/controller drivers. Key symbols: DAI names `SAMSUNG_I2S_DAI`, `SAMSUNG_I2S_DAI_SEC`, divider ID `SAMSUNG_I2S_DIV_BCLK`, and sysclk/operation-clock IDs `SAMSUNG_I2S_*`. Dependencies/integration: used by machine drivers and `i2s.c` for `set_sysclk()` / `set_clkdiv()` calls. Risks/study notes: values are ABI-like within the ASoC driver stack; machine drivers depend on these numeric IDs matching controller expectations.
