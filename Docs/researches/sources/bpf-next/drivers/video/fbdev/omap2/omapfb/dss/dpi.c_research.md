# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dpi.c

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dpi.c`
- Purpose: implements the OMAP DPI output driver, including clock selection/calculation, output registration, DT/non-DT setup, and enable/disable flow for parallel LCD panels.
- Important state lives in `struct dpi_data`: regulator/PLL handles, `timings`, `mgr_config`, `data_lines`, `output`, lock, and DT-port bookkeeping via `port_initialized`.
- Clocking is split between DSS FCK and an alternate PLL path. `dpi_get_pll()`, `dpi_get_alt_clk_src()`, `dpi_dsi_clk_calc()`, `dpi_dss_clk_calc()`, `dpi_set_dsi_clk()`, and `dpi_set_dispc_clk()` choose per-SoC sources and compute dividers using `dss_pll_*`, `dss_div_calc()`, and `dispc_div_calc()`.
- Integration role: `dpi_connect()` attaches a `omap_dss_device` to an overlay manager, `dpi_display_enable()` programs source muxing, optional `vdds_dsi` regulator, runtime PM via `dispc_runtime_get()`, PLL enable, timings, and manager enable; `dpi_display_disable()` unwinds that path.
- DT integration is split: legacy/component path uses `dpi_bind()`/`dpi_init_output()`, while graph ports use `dpi_init_port()`/`dpi_init_output_port()` and read endpoint `data-lines`.
- Risks: pixel clock may be silently adjusted in `dpi_set_mode()` if no exact divider exists; channel mapping is hardcoded by SoC/version and port number; odd-divider rejection above 100 MHz is hardware-driven and can reduce clock solution space.
- Study notes: track the dependency chain from `dpi_check_timings()` to `dpi_*_clk_calc()` to understand how requested timings are normalized before manager programming.
