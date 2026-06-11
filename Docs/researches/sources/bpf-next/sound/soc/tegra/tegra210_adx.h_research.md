# Research: sources/bpf-next/sound/soc/tegra/tegra210_adx.h

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_adx.h`
- Purpose: Register/field definitions and private structs for the ADX driver.
- Important symbols/config: RX/TX/CFG-RAM register offsets, soft-reset and RAM-control bits, `TEGRA210_ADX_RAM_DEPTH` vs `TEGRA264_ADX_RAM_DEPTH`, byte-mask counts, max channel counts, and `TEGRA_ADX_IN_DAI_ID`.
- Dependencies/integration: `struct tegra210_adx_soc_data` carries the regmap config, extra control table, RAM geometry, and CYA offset; `struct tegra210_adx` stores the live regmap plus the RAM image (`map`) and enable masks.
- ABI/binary relevance: The RAM depth, byte-mask count, and register offsets determine how many routing entries userspace can program and where those entries land in hardware.
- Study notes: The Tegra264 CFG-RAM block is shifted by `TEGRA264_ADX_CYA_OFFSET`, which is why the `.c` file consistently adds `cya_offset` when touching CFG RAM registers.
