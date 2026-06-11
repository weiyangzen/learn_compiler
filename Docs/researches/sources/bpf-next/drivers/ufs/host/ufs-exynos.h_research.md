# Research: sources/bpf-next/drivers/ufs/host/ufs-exynos.h

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-exynos.h`
- Purpose: Exynos private ABI header defining vendor MIB offsets, timing conversion helpers, per-SoC data structures, and MMIO accessors.
- Important symbols: `struct exynos_ufs_uic_attr`, `struct exynos_ufs_drv_data`, `struct ufs_phy_time_cfg`, and `struct exynos_ufs`; option bits such as `EXYNOS_UFS_OPT_BROKEN_AUTO_CLK_CTRL`, `...USE_SW_HIBERN8_TIMER`, `...UFSPR_SECURE`; helper macros for lane iteration and vendor timing-field encoding.
- Dependencies/integration: consumed by `ufs-exynos.c` to keep SoC data tables and PHY timing logic structured; exposes `exynos_ufs_calc_time_cntr()` and inline toggles for debug/override mode.
- Risks: many macros encode bit packing of hardware timing registers, so misuse can silently corrupt PHY programming; comments already note at least one GS101 offset mismatch versus TRM.
- Study notes: most “magic numbers” in the `.c` file become understandable only with this header open.
