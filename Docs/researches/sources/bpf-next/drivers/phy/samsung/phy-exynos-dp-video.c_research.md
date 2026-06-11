# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos-dp-video.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos-dp-video.c`
- Purpose: minimal Exynos DP video PHY power-isolation toggler.
- Important symbols: `struct exynos_dp_video_phy`, SoC data `exynos5250_dp_video_phy` and `exynos5420_dp_video_phy`, `exynos_dp_video_phy_power_on()/off()`.
- Configuration/register model: only one PMU/syscon offset per SoC (`EXYNOS5_DPTX_PHY_CONTROL` or `EXYNOS5420_DPTX_PHY_CONTROL`), toggling `EXYNOS4_PHY_ENABLE`.
- Dependencies: generic PHY, regmap/syscon, DT matching.
- Integration role: provides a simple PHY handle to DP controller code; no clocking, reset, or tuning logic lives here.
- Risks: assumes parent PMU syscon or fallback phandle exists; no additional sequencing or status checks are performed.
- Study notes: this file is effectively a thin wrapper around PMU bit control, with SoC variance isolated to one offset field.
