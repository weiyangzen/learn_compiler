# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/sdi.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/sdi.c`
DRM bridge/output driver for SDI, including pixel clock search, DSS LCD-manager setup, regulator/runtime enable sequencing, and OF datapairs parsing. Key pieces are `sdi_calc_clock_div()`, bridge `mode_valid`/`mode_fixup`/`enable`, and `sdi_init_port()`. Depends on DSS clock/divider helpers, runtime PM of DISPC, regulator, DRM bridge APIs, and `omapdss_device_init_output()`; integration role is another digital-output implementation sharing the same manager/bridge model as HDMI/VENC. Risks: clock search is heuristic and may widen tolerance up to 1 MHz, and SDI enable relies on early programming of shadowed divisors for PLL source correctness.
