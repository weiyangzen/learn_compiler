# Research: sources/bpf-next/drivers/gpu/drm/bridge/th1520-dw-hdmi.c

Source group: `group-001621-0350bfa6a69a`
Grouped report: `Docs/researches/groups/group-001621-0350bfa6a69a_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/th1520-dw-hdmi.c`
- Purpose: Thin T-Head TH1520 platform wrapper around the Synopsys `dw_hdmi` core, mainly supplying PHY tuning tables, reset/clock acquisition, and mode limits.
- Important symbols/config: `struct th1520_hdmi_phy_params` is a table mapping max pixel clock to PHY register values; `th1520_hdmi_mode_valid()` caps output at 594 MHz; `th1520_hdmi_phy_configure()` picks the first matching table row and writes it through `dw_hdmi_phy_i2c_write()`.
- Dependencies: `dw_hdmi` platform API, pixel clock, two reset controls (`main`, `apb`), platform device binding, and standard DRM mode definitions.
- Integration role: This file does not implement its own connector/bridge logic; it delegates almost everything to `dw_hdmi_probe()` and only provides `plat_data` callbacks and resources.
- Risks/study notes: The driver is intentionally table-driven, so supporting new PHY ranges means editing `th1520_hdmi_phy_params[]`. There is a visible probe bug: after `hdmi->dw_hdmi = dw_hdmi_probe(...)`, the error check uses `IS_ERR(hdmi)` instead of `IS_ERR(hdmi->dw_hdmi)`, so failure detection appears wrong in the code shown.
