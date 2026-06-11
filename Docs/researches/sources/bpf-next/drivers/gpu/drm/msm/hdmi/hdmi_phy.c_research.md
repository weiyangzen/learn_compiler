# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy.c`
- Purpose: generic HDMI PHY platform driver: maps PHY MMIO, acquires regulators/clocks, enables runtime PM, and dispatches to SoC-specific PHY/PLL init.
- Important symbols: `msm_hdmi_phy_resource_init()`, `msm_hdmi_phy_resource_enable/disable()`, `msm_hdmi_phy_powerup/powerdown()`, `msm_hdmi_phy_pll_init()`, and `msm_hdmi_phy_probe()`.
- Dependencies: DT match data (`struct hdmi_phy_cfg`), regulators, clocks, runtime PM, `msm_ioremap()`, and SoC-specific `msm_hdmi_pll_*_init()` helpers.
- Integration role: common resource layer under the SoC-specific PHY configuration files. The DT table selects the right `hdmi_phy_cfg`.
- Risks: `msm_hdmi_phy_resource_enable()` logs clock-enable failures but does not unwind previously enabled clocks/regulators or runtime PM before returning error. Probe similarly returns on some failure paths after enabling resources. This file is resource-lifecycle critical.
- Study notes: the generic driver does not know register programming details; those live in `hdmi_phy_*` and `hdmi_pll_*` files. `powerup/powerdown` hooks are optional.
