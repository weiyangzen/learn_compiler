# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-mipi-dphy.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-mipi-dphy.c`
- Purpose: digital/control-side MIPI D-PHY driver for AXG; it wraps an `"analog"` child PHY and programs the controller timing/state registers exposed by this block.
- Important symbols: `phy_meson_axg_mipi_dphy_priv` stores `regmap`, `clk`, `reset`, child `analog` PHY, and cached `phy_configure_opts_mipi_dphy`; `phy_meson_axg_mipi_dphy_power_on()` computes lane byte clock period and writes `MIPI_DSI_*` timing registers from validated MIPI D-PHY config.
- Dependencies: Linux generic PHY API, regmap MMIO, `clk`, reset controller, and another PHY obtained as `"analog"`. Device tree match is `"amlogic,axg-mipi-dphy"`.
- Integration role: sits above the analog PHY; `configure()` validates and forwards opts to the child analog PHY, then `power_on()` programs controller timing and lane power state based on `config.lanes`.
- Risks: `memcpy(&priv->config, opts, sizeof(priv->config))` copies from the union base rather than `&opts->mipi_dphy`; likely works because the member is first, but it is structurally brittle. Timing math depends on `hs_clk_rate` being sane; no explicit zero check beyond validator. Magic constants for watchdog/ULPS/analog timings are unexplained.
- Study notes: power sequencing is `phy_power_on(analog)` first, then enable local clocks/divider/reset pulse, then write timing registers, then lane power mask and ESC clock sync trigger.
