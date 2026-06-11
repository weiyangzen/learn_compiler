# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8996.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_phy_8996.c`
- Purpose: full 8996 HDMI PLL/PHY clock implementation using CCF, with dynamic calculation of VCO/post-dividers and detailed per-lane programming.
- Important symbols: `struct hdmi_pll_8996`, `struct hdmi_8996_phy_pll_reg_cfg`, `pll_get_post_div()`, `pll_calculate()`, `hdmi_8996_pll_set_clk_rate()`, `hdmi_8996_pll_prepare()`, and `msm_hdmi_pll_8996_init()`.
- Dependencies: clock framework, MMIO regions `hdmi_pll` and `hdmi_tx_l[0-3]`, `platform_get_drvdata()` to reach `struct hdmi_phy`, and many PHY/PLL register constants from `hdmi.h`.
- Integration role: provides the pixel clock source for the 8996 HDMI PHY and registers an OF clock provider named `hdmipll`. The file also exports `msm_hdmi_phy_8996_cfg` for resource names.
- Risks: dense numeric tuning logic with threshold-dependent lane settings; any arithmetic or table mistake produces signal/lock issues rather than obvious software failure. `msm_hdmi_phy_8996_cfg` has resources only, so most actual power sequencing happens inside PLL ops, not generic `powerup/powerdown`.
- Study notes: read in layers: helper math, post-divider search, register-value derivation, then the write sequence. `recalc_rate()` reconstructs rate from lock-compare registers rather than caching requested rate.
