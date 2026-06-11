# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_pll_8960.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_pll_8960.c`
- Purpose: table-driven CCF clock driver for the 8960 HDMI PLL.
- Important symbols: `struct pll_rate`, `freqtbl[]`, `find_rate()`, `hdmi_pll_enable/disable/set_rate/determine_rate/recalc_rate()`, and `msm_hdmi_pll_8960_init()`.
- Dependencies: CCF, PHY MMIO, and many PLL register constants. It also reaches the paired PHY through `platform_get_drvdata()`.
- Integration role: exposes the 8960 HDMI PLL as a clock source and binds it into OF clock lookup. The table maps common HDMI pixel clocks to fixed register programming sets.
- Risks: `hdmi_pll_enable()` retries lock acquisition but returns `0` even if lock never arrives, so failure can be silent. `find_rate()` snaps requests to the closest supported table entry rather than true arbitrary rates.
- Study notes: this file is mostly legacy clock-table plumbing. Compare it with the computed 8996/8998 drivers to see the evolution from fixed rate tables to algorithmic divider search.
