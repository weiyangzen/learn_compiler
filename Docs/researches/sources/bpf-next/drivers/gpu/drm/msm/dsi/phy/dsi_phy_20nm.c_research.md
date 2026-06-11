# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_20nm.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_20nm.c`
- Purpose: minimal 20nm D-PHY implementation without a local PLL driver, focused on regulator control, lane setup, and timing register programming.
- Important symbols: `dsi_20nm_dphy_set_timing()` maps common timing fields into 20nm registers; `dsi_20nm_phy_regulator_ctrl()` handles LDO vs non-LDO regulator programming; `dsi_20nm_phy_enable()` configures strengths, per-lane constants, timing, and final power-up.
- Dependencies/configuration: depends on `dsi_phy.h`, `dsi.xml.h`, `dsi_phy_20nm.xml.h`; uses common `msm_dsi_dphy_timing_calc()` and `phy->regulator_ldo_mode`; requires a separate PHY regulator MMIO block (`has_phy_regulator = true`).
- Integration role: exported through `dsi_phy_20nm_cfgs`; common core supplies PM/regulator enable and chooses this backend via DT compatible.
- Risks: no PLL hooks here, so clocking is external to this file; lane programming is mostly fixed constants; `cfg_4[]` and lane mappings are opaque and undocumented in-source.
- Study notes: 20nm is one of the simpler backends and a good baseline for understanding common timing-field-to-register mapping before reading later PHYs.
