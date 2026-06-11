# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8998.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8998.c`
- Purpose: 8998-era HDMI PLL/PHY CCF implementation, similar in structure to 8996 but with different divider search, lane controls, and register model.
- Important symbols: `struct hdmi_pll_8998`, `struct hdmi_8998_phy_pll_reg_cfg`, `pll_get_post_div()`, `pll_calculate()`, `hdmi_8998_pll_set_clk_rate()`, `hdmi_8998_pll_prepare()`, and `msm_hdmi_pll_8998_init()`.
- Dependencies: same broad stack as 8996: CCF, MMIO mappings for common block and four TX lanes, DT clock provider registration, and `hdmi_phy_read/write()`.
- Integration role: clock provider and lane-programming backend for 8998 HDMI output; `msm_hdmi_phy_8998_cfg` declares regulator/clock resources.
- Risks: `recalc_rate()` just returns cached `pll->rate`, so it reflects requested software state, not hardware readback. Post-divider selection includes threshold heuristics around comparator ranges; bring-up issues here are likely hard to debug without tracing actual programmed values.
- Study notes: unlike 8996, this file stores the last programmed rate explicitly. The lane config writes are simpler but the divider search logic is more constrained.
