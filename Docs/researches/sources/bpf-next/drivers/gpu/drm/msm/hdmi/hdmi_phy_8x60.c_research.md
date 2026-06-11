# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8x60.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8x60.c`
- Purpose: fixed power-up/power-down sequencing for the older 8x60 HDMI PHY.
- Important symbols: `hdmi_phy_8x60_powerup()`, `hdmi_phy_8x60_powerdown()`, and `msm_hdmi_phy_8x60_cfg`.
- Dependencies: low-level PHY registers plus one pixel-clock-specific branch for `27000000`.
- Integration role: SoC-specific `powerup/powerdown` backend selected by DT via the generic PHY driver.
- Risks: programming is almost entirely magic numbers and staged power bit toggles; one wrong bit changes analog bring-up behavior.
- Study notes: this is useful for studying the older “power domain / driver / PLL / retiming” sequence before the later QSERDES-style PHYs.
