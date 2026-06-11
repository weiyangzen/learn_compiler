# Research: sources/bpf-next/sound/soc/tegra/tegra210_mvc.h

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_mvc.h`
- Purpose: Tegra210 MVC register/bitfield definitions, volume/mute helpers, curve enum, gain-param struct, and per-device software state.
- Important symbols: `TEGRA210_MVC_REG_OFFSET()` and `TEGRA210_MVC_GET_CHAN()` map per-channel registers; `TEGRA210_GET_MUTE_VAL()` extracts packed mute bits; `TEGRA210_MVC_CTRL_DEFAULT` and `TEGRA210_MVC_INIT_VOL_DEFAULT_*` define reset behavior.
- Dependencies/integration: shared by the MVC driver; constants shape userspace control ranges and internal volume encoding.
- Risks: the meaning of stored `volume[]` changes with `curve_type`, so callers must always convert through helper functions rather than interpreting raw cached integers directly.
- Study notes: `NUM_GAIN_POLY_COEFFS` sizes the polynomial coefficient RAM payload written during `hw_params`.
