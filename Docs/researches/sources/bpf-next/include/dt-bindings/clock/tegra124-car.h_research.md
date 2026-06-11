# Research: sources/bpf-next/include/dt-bindings/clock/tegra124-car.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra124-car.h`
Purpose: Tegra124-specific tail over `tegra124-car-common.h`. Important symbols: adds Tegra124-only IDs for `PLL_X`, `PLL_X_OUT0`, `CCLK_G`, `CCLK_LP`, and final `TEGRA124_CLK_CLK_MAX`. Dependencies/integration: consumers should include this SoC-specific header rather than the common one when targeting Tegra124. Risks/study: this file is intentionally thin; its main job is to bind common numbering to Tegra124-specific late IDs and bounds.
