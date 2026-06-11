# Research: sources/bpf-next/sound/soc/samsung/i2s.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/i2s.c`
Purpose: main Samsung I2S controller driver supporting multiple IP versions, optional secondary DAI, optional internal DMA, clock-provider export, runtime PM, and TDM-capable variants. Key symbols: `struct samsung_i2s_priv`, `struct i2s_dai`, `config_setup()`, `i2s_set_sysclk()/set_fmt()/hw_params()/trigger()`, `samsung_i2s_probe()`, variant tables `i2sv*_dai_type`, and the secondary-device creation path. Dependencies/integration: uses `i2s-regs.h`, `dmaengine.c` wrapper, `idma`, OF/platform data, clock framework, runtime PM, and registers 1 or 2 DAIs plus optional clock provider. Risks/study notes: concurrency is nontrivial (`lock` vs `pcm_lock`); “manager” arbitration between primary/secondary DAIs constrains active reconfiguration; PM reference handling spans startup/trigger/shutdown; secondary DAI is realized as a separate platform device with driver override.
