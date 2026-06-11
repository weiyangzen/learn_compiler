# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-tx.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-tx.c`
- Purpose: top-level i.MX8MP HDMI TX driver wrapping Synopsys DW-HDMI, optionally with component-bound audio sidecar.
- Important symbols/config: `imx8mp_hdmi_mode_valid()` enforces pixel-clock range, tolerance against `clk_round_rate()`, and rejects dblclk/interlace; custom PHY ops mostly delegate to generic DW-HDMI behavior with reset-based HPD setup.
- Dependencies/integration: DW-HDMI platform data/probe/remove/resume APIs, component framework for optional PAI block on `port@2`, pixel clock provider.
- Risks/study notes: mode tolerance is intentionally loose (0.5%) to accommodate clock generator limits; suspend handler is empty, so resume assumes DW-HDMI state restoration is sufficient.
