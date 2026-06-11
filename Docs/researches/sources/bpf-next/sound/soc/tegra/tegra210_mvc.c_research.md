# Research: sources/bpf-next/sound/soc/tegra/tegra210_mvc.c

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_mvc.c`
- Purpose: Tegra210 MVC driver for volume control, mute, curve-type selection, polynomial gain RAM initialization, CIF setup, DAPM wiring, and runtime PM handling.
- Important symbols: `tegra210_mvc_conv_vol()` converts ALSA user volume units into hardware Q24/Q8 depending on `curve_type`; `tegra210_mvc_update_vol()` and `tegra210_mvc_update_mute()` gate changes through `TEGRA210_MVC_SWITCH`; `tegra210_mvc_reset_vol_settings()` reinitializes all channel volumes when curve type changes.
- Dependencies/integration: uses `tegra_set_cif()` and registers as `nvidia,tegra210-mvc`; keeps software copies of channel volumes and `ctrl_value` in `struct tegra210_mvc`.
- Risks: DAI declarations include `S8`, but CIF programming rejects it; several control paths rely on cached software state more than readback, so mismatches after unexpected hardware reset would be hard to detect; `Curve Type` changes are blocked while MVC is enabled, which is correct but easy to trip from userspace sequencing.
- Study notes: master controls are implemented by using channel 0 registers and toggling `TEGRA210_MVC_PER_CHAN_CTRL_EN`; runtime resume rewrites `CTRL` and retriggers the volume switch after regcache sync.
