# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8x74.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8x74.c`
- Purpose: fixed register sequence for 8x74/8084 HDMI PHY analog setup.
- Important symbols: `hdmi_phy_8x74_powerup()`, `hdmi_phy_8x74_powerdown()`, `msm_hdmi_phy_8x74_cfg`.
- Dependencies: `hdmi_phy_write()` and 8x74-specific register constants; requires regulators `core-vdda` and `vddio`, clocks `iface` and `alt_iface`.
- Integration role: DT-selected PHY configuration for 8x74-class platforms.
- Risks: no dynamic tuning by mode; behavior depends entirely on predefined analog values.
- Study notes: much simpler than 8996/8998; good reference for the pre-CCF-PLL generation.
