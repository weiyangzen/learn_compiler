# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dss.c

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dss.c`
- Purpose: top-level DSS hardware driver and component master. It manages DSS core registers, clock source muxing, feature tables per SoC, debugfs, runtime PM context save/restore, child-port initialization, and DRM platform device creation.
- Important symbols: `dss_select_dsi_clk_source`, `dss_select_lcd_clk_source`, `dss_div_calc`, `dss_runtime_get`/`put`, `dss_probe_hardware`, `dss_init_ports`, `dss_bind`/`unbind`, `omap_dss_init`/`exit`, and the `dss_features` tables (`omap24xx_dss_feats`, `omap44xx_dss_feats`, `dra7xx_dss_feats`, etc.).
- Dependencies: common clock, PM runtime, syscon/regmap, component framework, OF graph/device population, DSS port helpers (`dpi_*`, `sdi_*`), PLL helpers, and DISPC hooks.
- Integration role: central clock/router layer for display outputs. DSI and HDMI code call into it for clock source selection and PLL registration; it also discovers/hosts child display IP blocks and spawns the `omapdrm` platform device after components bind.
- Configuration surface: OF match tables plus `soc_device_match()` decide feature sets; optional `syscon-pll-ctrl` phandle provides extra PLL mux control; `reg-names` determines whether video PLL instances exist.
- Risks: clock mux rules are heavily SoC/channel-specific and partly enforced with `WARN_ON`/`BUG`; component probing intentionally skips `rfbi`, which is a functional workaround; runtime context save/restore only covers a small register subset.
- Study notes: the best reading order is feature tables -> clock selection helpers -> probe/bind path. When DSI/HDMI code changes clock parents, this file is the authority on what combinations are legal.
