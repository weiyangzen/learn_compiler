# Research: sources/bpf-next/sound/soc/tegra/tegra210_mixer.c

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_mixer.c`
- Purpose: Tegra210 audio mixer driver with 10 RX inputs, 5 TX outputs, per-input programmable gain RAM, DAI definitions, DAPM routing, and runtime PM/regcache support.
- Important symbols: `tegra210_mixer_configure_gain()` writes default polynomial coefficients, stored gain, duration parameters, and a done trigger into gain-config RAM; `tegra210_mixer_gain_ctls[]` exposes normal and instant gain controls per RX input; `adder1`..`adder5` plus `tegra210_mixer_routes[]` implement the input-to-output crosspoint mixer.
- Dependencies/integration: uses `tegra_set_cif()` from `tegra_cif.h`; registers as `nvidia,tegra210-amixer`; gain state is cached in `struct tegra210_mixer.gain_value[]` and applied during input `hw_params`.
- Risks: DAI capabilities advertise `SNDRV_PCM_FMTBIT_S8`, but `tegra210_mixer_set_audio_cif()` only accepts S16/S24/S32; runtime suspend/resume restores regcache only, not gain RAM contents, so hardware gain programming may be lost until the next control write or RX `hw_params`; `pm_runtime_get_sync()` return values are ignored.
- Study notes: regmap helpers fold repeated RX/TX register banks back to one base definition using `MIXER_REG_BASE()`; TX DAIs use `dai->id - TEGRA210_MIXER_RX_MAX` to map component DAI ids onto TX register banks.
