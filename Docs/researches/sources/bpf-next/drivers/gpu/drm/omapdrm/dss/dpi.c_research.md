# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dpi.c

Source group: `group-001755-f762838ef100`
Grouped report: `Docs/researches/groups/group-001755-f762838ef100_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dpi.c`
- Purpose: DPI output/bridge driver for OMAP DSS. It chooses a clock source, computes PLL/DISPC divisors for requested pixel clocks, configures the LCD manager, and exposes a DRM bridge/output.
- Important symbols/configuration:
  - `struct dpi_data` holds platform/DSS context, chosen PLL/clock source, manager config, current pixel clock, data line width, and embedded `omap_dss_device` plus `drm_bridge`.
  - Clock calculation context `struct dpi_clk_calc_ctx` carries requested clock bounds and computed PLL/DISPC divider results.
  - `dpi_get_clk_src*()` hardcodes preferred clock-source routing by DSS model and channel.
  - DRM bridge ops implement attach/mode validation/fixup/mode_set/enable/disable.
- Dependencies:
  - Uses DSS clock/PLL APIs (`dss_pll_*`, `dss_div_calc`, `dss_select_lcd_clk_source`, `dss_mgr_*`, `dispc_runtime_get/put`).
  - Uses OF graph parsing for endpoint `data-lines`, regulator API for legacy `vdds_dsi`, and DRM bridge framework for integration.
- Integration role:
  - `dpi_init_port()` creates one DPI output per DT port, assigns a fixed DISPC channel based on SoC/model, and registers it with OMAP DSS plus DRM bridge plumbing.
  - Enable path powers the optional regulator, runtime-resumes DISPC, selects source, enables PLL if present, computes/programs clocks, configures LCD manager, then enables the display manager.
  - Mode validation/fixup depends on actual achievable clocking rather than only nominal mode constraints.
- Risks:
  - Channel selection is explicitly hardcoded and noted as a temporary simplification; new routing topologies may not fit.
  - Clock search has multiple heuristics and SoC-specific source preferences; mistakes show up as mode rejection or subtly wrong adjusted clocks.
  - Bridge enable unwinds multiple resources manually; failure-path regressions could leak PLL/regulator/power state.
- Study notes:
  - The core logic is the clock search chain: requested pixel clock -> PLL or DSS FCK candidate -> DISPC dividers -> manager config.
  - Read bridge ops together with `dpi_set_mode()` and `dpi_config_lcd_manager()` to see the exact handoff between DRM, DSS clocks, and DISPC manager programming.
