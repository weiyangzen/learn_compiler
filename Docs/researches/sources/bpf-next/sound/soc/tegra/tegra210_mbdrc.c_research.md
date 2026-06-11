# Research: sources/bpf-next/sound/soc/tegra/tegra210_mbdrc.c

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_mbdrc.c`
- Purpose: Tegra210 OPE subdriver for multiband dynamic range compression; defines reg defaults, a full default compressor profile (`mbdrc_init_config`), ALSA controls, regmap policy, runtime RAM programming, and DT child-regmap setup.
- Important symbols: `tegra210_mbdrc_write_ram()` streams biquad coefficients into AHUB RAM; `tegra210_mbdrc_controls[]` exposes mode/threshold/ratio/gain/biquad controls; `tegra210_mbdrc_component_init()` pushes defaults into registers and RAM; `tegra210_mbdrc_hw_params()` reloads biquad RAM when mode is not bypass.
- Dependencies/integration: uses `struct tegra210_ope` from `tegra210_ope.h` and its `mbdrc_regmap`; relies on ALSA SoC control helpers, runtime PM, regmap caching, and a DT child node named `dynamic-range-compressor`.
- Risks: threshold packing looks wrong in both `tegra210_mbdrc_threshold_put()` and `tegra210_mbdrc_component_init()` because values are shifted right before applying shifted masks, which would drop higher threshold fields; `fr_factor` is written with the attack mask/shift instead of release fields; biquad coeff `get` returns zeroed buffers rather than reading RAM; suspend/resume restores regcache but does not explicitly preserve MBDRC RAM contents.
- Study notes: repeated per-band registers are normalized through `TEGRA210_MBDRC_FILTER_PARAM_STRIDE`; control handling is split between plain bitfield reads/writes, threshold pack/unpack helpers, and RAM-only biquad programming.
