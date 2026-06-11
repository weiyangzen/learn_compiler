# Research: sources/bpf-next/sound/soc/tegra/tegra210_sfc.h

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_sfc.h`
- Purpose: SFC register definitions, rate/RAM constants, path enum, and minimal per-device state.
- Important symbols: `TEGRA210_SFC_NUM_RATES`, `TEGRA210_SFC_COEF_RAM_DEPTH`, and the RAM control bits define the coefficient-loader ABI; `enum tegra210_sfc_path` indexes per-path mono/stereo conversion settings in `struct tegra210_sfc`.
- Dependencies/integration: shared by the SFC driver; the state struct is intentionally small because conversion specifics live in the large static coefficient tables in the `.c` file.
- Risks: because `srate_in`/`srate_out` are stored as indices, any caller treating them as Hz would be wrong.
- Study notes: RX/TX CIF and RX/TX frequency registers are separate, which matches the split RX/TX DAI `hw_params` callbacks in the implementation.
