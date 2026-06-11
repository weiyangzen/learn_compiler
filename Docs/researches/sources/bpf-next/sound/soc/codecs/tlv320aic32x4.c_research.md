# Research: sources/bpf-next/sound/soc/codecs/tlv320aic32x4.c

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4.c`
- Purpose: main ASoC codec driver for TLV320AIC32x4/AIC32x6 and TAS2505, including controls, DAPM graph, clock programming, DT parsing, GPIO setup, regulator handling, and component registration.
- Important symbols: `struct aic32x4_priv`; exported `aic32x4_regmap_config`, `aic32x4_probe()`, `aic32x4_remove()`; DAI ops (`aic32x4_ops`); clock solver `aic32x4_setup_clocks()`; variant-specific component descriptors `soc_component_dev_aic32x4` and `soc_component_dev_aic32x4_tas2505`.
- Dependencies/integration: uses the clock names registered by `tlv320aic32x4-clk.c`; depends on regulators (`iov`, optional `ldoin`/`dv`/`av`), optional reset GPIO, DT `clock-names` lookup for `mclk`, and extensive ASoC control/DAPM APIs.
- Risks: `aic32x4_hw_params()` calls `aic32x4_setup_clocks()` and ignores its return value, so failed clock programming may not abort stream setup; many `clk_set_rate()`, `clk_set_parent()`, and component register writes ignore return codes; probe/component code duplicates large TAS2505/non-TAS2505 setup blocks; DT parsing only fills a subset of the private configuration fields.
- Study notes: the file contains two hardware workarounds explicitly documented in comments: ADC reset after capture and first-capture ADC power toggle; sample-rate support is driven by exhaustive search over NDAC/MDAC/NADC/MADC/DOSR/AOSR combinations against codec clock limits.
