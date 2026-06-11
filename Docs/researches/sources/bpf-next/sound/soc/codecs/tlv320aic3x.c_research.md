# Research: sources/bpf-next/sound/soc/codecs/tlv320aic3x.c

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic3x.c`
- Purpose: full ASoC codec implementation for the AIC3x family, including variant-specific widget graphs, PLL programming, TDM delay support, power sequencing, regulator integration, and GPIO/reset handling.
- Important symbols: `struct aic3x_priv`, `aic3x_regmap`, `aic3x_hw_params()`, `aic3x_set_power()`, `aic3x_set_bias_level()`, `aic3x_set_dai_fmt()`, `aic3x_set_dai_tdm_slot()`, `aic3x_init()`, `aic3x_component_probe()`, `aic3x_probe()`.
- Dependencies/integration: built on regmap cacheing, bulk regulators (`IOVDD`, `DVDD`, `AVDD`, `DRVDD`), optional reset GPIO, DT properties (`ai3x-gpio-func`, `ai3x-micbias-vg`, `ai3x-ocmv`), and extensive variant-specific DAPM/control registration.
- Risks: `aic3x_probe()` calls `gpiod_set_consumer_name(aic3x->gpio_reset, ...)` without a visible NULL guard after `devm_gpiod_get_optional()`; OF variant matching is fragile because the wrapper files do not populate `.data`; several paths assume exact register/layout differences by `model`, so wrong model selection is high impact.
- Study notes: PLL setup first tries bypass mode via `pll_q`, then searches integer `(j,r,p)` settings, then fractional `d`; the power path is cache-centric, with `regcache_cache_only()` used aggressively while rails are off.
