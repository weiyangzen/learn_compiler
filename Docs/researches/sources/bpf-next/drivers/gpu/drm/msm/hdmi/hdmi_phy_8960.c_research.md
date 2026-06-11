# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8960.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8960.c`
- Purpose: fixed register programming for the 8960 HDMI PHY.
- Important symbols: `hdmi_phy_8960_powerup()`, `hdmi_phy_8960_powerdown()`, and exported config `msm_hdmi_phy_8960_cfg`.
- Dependencies: `hdmi_phy_write()` and register definitions for `REG_HDMI_8960_PHY_REG*`.
- Integration role: plugs into the generic PHY driver through `msm_hdmi_phy_8960_cfg`, including one regulator (`core-vdda`) and one clock (`slave_iface`).
- Risks: hard-coded magic values with no rate-specific branching except a debug print; correctness is entirely board/SoC-specific.
- Study notes: unlike newer PHYs, this path does not implement a separate CCF PLL clock here; the generic driver pairs it with `msm_hdmi_pll_8960_init()` from another file.
