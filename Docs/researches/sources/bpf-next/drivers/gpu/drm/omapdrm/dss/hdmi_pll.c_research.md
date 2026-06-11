# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi_pll.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi_pll.c`
HDMI-specific wrapper around generic DSS PLL infrastructure. `hdmi_pll_enable()`/`disable()` coordinate runtime PM, DSS control gating, and wrapper PLL power commands; `hdmi_init_pll_data()` selects OMAP4 vs OMAP5 PLL hardware limits and registers the PLL. Depends on `pll.c` generic helpers, wrapper power control, clocks, and PM; it integrates the HDMI PLL as a named DSS PLL source. Risk/study note: enable/disable sequencing spans three control domains (clock framework, DSS control, wrapper power), so partial-failure behavior matters.
