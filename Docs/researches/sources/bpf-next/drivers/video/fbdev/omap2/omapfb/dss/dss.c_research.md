# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss.c

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss.c`
- Purpose: DSS core/master driver. It owns DSS register access, common clocks, runtime PM/context save-restore, clock-source muxing, video PLL discovery, DT port initialization, and component-master orchestration for child display blocks.
- Global singleton `dss` caches mapped base, clock handles/rates, PLL-control syscon/regmap, clock-source selections, saved register context, discovered feature table, and optional video PLL instances.
- Clock control is central here: `dss_select_dispc_clk_source()`, `dss_select_dsi_clk_source()`, and `dss_select_lcd_clk_source()` program `DSS_CONTROL`; `dss_div_calc()`, `dss_set_fck_rate()`, and `dss_setup_default_clock()` provide common divider/rate selection used by DPI/DSI.
- SoC-specific integration is expressed through `struct dss_features` instances with per-version parent clock names, divider limits, port layout, and `dpi_select_source()` callbacks (`omap2/3`, `omap4`, `omap5`, `dra7xx` variants).
- DT port handling is explicit: `dss_init_ports()` iterates graph ports and dispatches to `dpi_init_port()` or `sdi_init_port()` based on `dss.feat->ports[reg]`; `dss_uninit_ports()` mirrors cleanup.
- Bind flow: `dss_bind()` maps registers, gets clocks, initializes default FCK, probes video PLL syscon/regulator state, initializes ports, enables runtime PM, sets initial mux state, prints revision, then `component_bind_all()` attaches child blocks. `dss_probe()` builds the child-component match list, skipping `rfbi`.
- Runtime PM saves/restores selected DSS registers and toggles pinctrl plus bus throughput requests via `dss_set_min_bus_tput()`.
- Risks: the file is highly singleton-driven and assumes one DSS instance; cleanup around partially initialized video PLLs is hand-rolled; `rfbi` is intentionally skipped with a hardcoded hack; many mux functions use `BUG()` for invalid sources/channels.
- Study notes: this is the orchestration layer for the whole subset. Follow exported functions from here into `dpi.c`, `dsi.c`, and `hdmi4.c` to see how leaf drivers depend on DSS clock mux and runtime services.
