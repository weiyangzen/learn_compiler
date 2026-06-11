# Research: sources/bpf-next/sound/soc/tegra/tegra186_asrc.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra186_asrc.c`
- Purpose: ASoC component/DAI driver for Tegra186/Tegra264 asynchronous sample-rate conversion, exposing six active ASRC lanes plus a seventh RX path used for ratio-update/depacketizer routing.
- Key symbols/config: `tegra186_asrc` stores per-lane ratio source/int/frac/hwcomp/threshold state; `*_hw_params()` programs RX/TX thresholds and CIF packing via `tegra_set_cif()`, and TX additionally configures HW ratio compensation and SW ratio locking; controls expose ratio source, integer/fractional parts, HW compensation disable, and thresholds; runtime resume restores scratch ARAM address, global enable, cached regs, and SW ratios.
- Integration/risks/study notes: Depends on `tegra186_asrc.h`, `tegra_cif.h`, regmap cache, runtime PM, and DT `nvidia,tegra186-asrc` / `nvidia,tegra264-asrc`; lane IDs are split between RX DAIs `0..6` and TX DAIs `7..12`, so the `id - 7` convention is central; visible control tables appear to map “Stream6 Input Threshold” to stream `4` instead of `5`, and `regcache_sync()` resume errors are ignored.
