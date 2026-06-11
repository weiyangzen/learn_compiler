# Research: sources/bpf-next/drivers/memory/tegra/Kconfig

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/tegra/Kconfig`
Purpose: Kconfig definitions for NVIDIA Tegra memory controller and EMC drivers.

Important symbols/configuration:
- `TEGRA_MC` enables the generic Tegra memory controller core and selects `INTERCONNECT`.
- Per-SoC EMC drivers: `TEGRA20_EMC`, `TEGRA30_EMC`, `TEGRA124_EMC`, `TEGRA210_EMC`.
- `TEGRA210_EMC_TABLE` is an internal bool used to build the timing table object.

Dependencies/integration:
- SoC-specific defaults track `ARCH_TEGRA_*`.
- Older EMC drivers select devfreq/DDR or PM_OPP as needed.

Risks:
- EMC and MC are separate build units; enabling only one side may leave some bandwidth/timing functionality unavailable depending on platform.

Study notes:
- This file shows the architectural split: `mc.c` is the common controller core, while EMC drivers are separate frequency/timing managers.
