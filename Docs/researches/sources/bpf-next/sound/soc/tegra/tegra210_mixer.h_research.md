# Research: sources/bpf-next/sound/soc/tegra/tegra210_mixer.h

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_mixer.h`
- Purpose: register offsets, RAM addressing helpers, sizing constants, and small state structs for the Tegra210 mixer block.
- Important symbols: `TEGRA210_MIXER_GAIN_CFG_RAM_ADDR_0` and `_STRIDE` define per-input RAM windows; `NUM_GAIN_POLY_COEFFS`, `NUM_DURATION_PARMS`, `REG_CFG_DONE_TRIGGER`, and `VAL_CFG_DONE_TRIGGER` describe the gain-RAM programming ABI.
- Dependencies/integration: consumed by `tegra210_mixer.c`; `struct tegra210_mixer_gain_params` matches the write order used by `tegra210_mixer_configure_gain()`.
- Risks: the driver depends on these addressing macros being exact because RAM writes are issued as raw offsets rather than named field writes.
- Study notes: RX/TX counts and limits are used both for DAI table sizing and for regmap address normalization.
