# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_phy.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_phy.c`
- Purpose: HDMI TX PHY lane parsing, lane-to-pad/polarity programming, feature selection by SoC generation, and PHY initialization/configuration.
- Important symbols: `hdmi_phy_parse_lanes()`, `hdmi_phy_configure()`, `hdmi_phy_init()`, feature table `hdmi_phy_features`, and lane permutation table `pad_cfg_list`.
- Dependencies: `omapdss_get_version()`, register helpers from HDMI/DSS headers, platform resource mapping.
- Integration role: sits below HDMI4/5 top-level drivers; converts OF/default lane wiring into PHY register programming and clock mode selection.
- Risks: global `phy_feat` means features are process-global, not per-device; lane parsing assumes exact paired lane encoding; unexpected permutations fall back to index 0 after `WARN_ON`.
- Study notes: `freqout` selection depends on whether TMDS uses LF or HF bit clock and SoC max PHY rate; OMAP5+ additionally toggles BIST control bit 11 before LDO-on sequencing.
