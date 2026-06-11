# Research: sources/bpf-next/sound/soc/tegra/tegra30_ahub.c

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra30_ahub.c`
- Purpose: core Tegra30/114/124 AHUB driver providing global APBIF/AHUB regmaps, runtime PM, child-device population, CIF formatter helpers, exported FIFO allocation/routing APIs, and SoC-specific reset/CIF differences.
- Important symbols: exported helpers `tegra30_ahub_allocate_*_fifo()`, `enable/disable/free_*_fifo()`, and `set/unset_rx_cif_source()` form the public control API for child audio blocks; `tegra30_ahub_runtime_resume()` asserts resets, enables clocks, deasserts resets, and syncs both regmaps; `tegra30_ahub_set_cif()`/`tegra124_ahub_set_cif()` pack generic CIF config structs into hardware-specific bit layouts.
- Dependencies/integration: uses a global singleton `static struct tegra30_ahub *ahub`; probe creates APBIF and AHUB regmaps from two MMIO resources, selects SoC data from DT match, and `of_platform_populate()` spawns child devices.
- Risks: the singleton design assumes a single AHUB instance system-wide; exported helpers ignore `pm_runtime_get_sync()` error returns; allocator/setup paths hardcode a narrow default configuration (16-bit stereo, 4 APBIF channels) and the file comments admit many hardware features are still unsupported.
- Study notes: APBIF and AHUB are separate register spaces with separate regmaps; this driver is infrastructure, not a user-facing audio module, so the exported APIs and CIF packers are the main artifacts to trace.
