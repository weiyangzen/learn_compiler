# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos-mipi-video.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos-mipi-video.c`
- Purpose: shared Exynos/S5PV210 MIPI CSI/DSI PHY driver with per-SoC regmap/register descriptions.
- Important symbols: `struct mipi_phy_device_desc`, `struct exynos_mipi_video_phy`, `__set_phy_state()`, `exynos_mipi_video_phy_xlate()`, SoC descriptors for s5pv210/exynos5420/exynos5433/exynos7870.
- Configuration/register model: each PHY instance defines enable and reset register/mask pairs plus an optional coupled PHY ID, allowing shared-power and split-reset behavior across camera/display domains.
- Dependencies: generic PHY, regmap/syscon, spinlocks, Exynos PMU/sysreg headers.
- Integration role: exposes multiple PHYs from one device node via phandle args indexing, coordinating shared power rails and resets between coupled CSIS/DSIM pairs.
- Risks: logic relies on `phy->power_count` of the coupled PHY while under a spinlock; this is compact but tightly coupled to PHY core semantics and hard to reason about during concurrent power transitions.
- Study notes: newer SoCs move reset bits out of PMU into DISP/CAM sysregs, which is why the driver carries multiple regmaps per instance.
