# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos7-ufs.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos7-ufs.c`
- Purpose: Exynos7-specific calibration data and metadata for the shared Samsung UFS PHY driver.
- Important symbols/config: `exynos7_pre_init_cfg`, `exynos7_pre_pwr_hs_cfg`, `exynos7_post_pwr_hs_cfg`, exported `exynos7_ufs_phy`.
- Dependencies: only `phy-samsung-ufs.h`; runtime logic lives in `phy-samsung-ufs.c`.
- Integration role: declares PMU isolation bit location, required clocks, CDR lock status offset, and calibration sequences keyed by PHY state.
- Risks: calibration values are opaque table data; comments note ordering requirements for some registers, so reordering entries would be unsafe.
- Study notes: uses the generic `samsung_ufs_phy_wait_for_lock_acq()` for post-HS CDR lock handling.
