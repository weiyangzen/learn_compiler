# Research: sources/bpf-next/sound/soc/tegra/tegra210_amx.c

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_amx.c`
- Purpose: ASoC driver for AMX, the 4-to-1 audio multiplexer block. It configures RX/TX CIFs, restores RAM-based byte maps, and optionally enables auto-disable behavior on newer SoCs.
- Important symbols/config: `tegra210_amx_write_map_ram()` restores mapping RAM and output byte-enable masks; `tegra210_amx_startup()` waits for idle then soft-resets; `tegra210_amx_in_hw_params()` optionally programs per-input frame-period/auto-disable registers and then configures the RX CIF; runtime resume forces `RX_DEP` to `TEGRA210_AMX_WAIT_ON_ANY`.
- Dependencies/integration: Uses `tegra_cif.h` for CIF programming, `regmap` for register/CFG-RAM access, DAPM for the RX1..RX4 -> TX signal graph, and SoC metadata for larger Tegra264 RAM/control ranges.
- Risks: Probe mutates the global `tegra210_amx_dais[]` template only at `TEGRA_AMX_OUT_DAI_ID` and only for `capture.channels_max`; if wider channel support is expected on both directions, this is a detail to verify. Like ADX, the byte-map controls use `256` as a sentinel “disabled” value, so the real hardware state is split across `map[]` and `byte_mask[]`.
- Study notes: The key SoC difference is not the control flow but the register window: Tegra194/Tegra264 add frame-period and auto-disable registers, while Tegra264 also doubles RAM depth and byte-mask count.
