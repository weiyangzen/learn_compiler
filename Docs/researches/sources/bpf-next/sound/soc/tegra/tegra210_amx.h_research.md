# Research: sources/bpf-next/sound/soc/tegra/tegra210_amx.h

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_amx.h`
- Purpose: Register and state definition header for AMX.
- Important symbols/config: RX/TX/global/CFG-RAM offsets, Tegra194/Tegra264 auto-disable and frame-period extensions, control field masks, RAM geometry, and `TEGRA_AMX_OUT_DAI_ID`.
- Dependencies/integration: `struct tegra210_amx_soc_data` lets the C driver switch between plain Tegra210, Tegra194 with auto-disable, and Tegra264 with wider channels/extra controls. `struct tegra210_amx` holds the RAM image and byte-enable masks used by the mixer controls.
- ABI/binary relevance: The `reg_offset` and extra frame-period ranges are the hardware-visible difference between SoC variants; they determine where auto-disable programming lands.
- Study notes: `TEGRA210_AMX_WAIT_ON_ALL/ANY` only appear in resume-time control setup, but they explain the driver’s default synchronization policy across the four RX inputs.
