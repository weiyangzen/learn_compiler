# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dsi.h

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dsi.h`
- Purpose: DSI register definitions, interrupt bitfields, timing/config structs, quirk tables, and the large `struct dsi_data` state container used by `dsi.c`.
- Important symbols: `struct dsi_reg`, `DSI_REG(...)`, all `DSI_*` register macros, IRQ masks (`DSI_IRQ_*`, `DSI_VC_IRQ_*`, `DSI_CIO_IRQ_*`), mode/transfer enums, `struct omap_dss_dsi_videomode_timings`, `struct omap_dss_dsi_config`, `struct dsi_clk_calc_ctx`, `struct dsi_of_data`, `struct dsi_data`.
- Dependencies: DRM MIPI DSI types, core DSS clock/PLL types from `dss.h`, and Linux device/sync primitives embedded in `dsi_data`.
- Integration role: this is the ABI between DSI implementation code and the broader DSS subsystem: it defines how register blocks, clock calculations, VC state, IRQ tables, and output/bridge state are represented.
- Risks: `dsi_data` mixes runtime PM, IRQ, clocking, TE GPIO, workqueues, display mode state, and DRM output state in one struct, so lifetime/locking discipline matters. IRQ slot tables are fixed-size (`DSI_MAX_NR_ISRS = 2`), which constrains callback registration.
- Study notes: read this before `dsi.c`; the file explains the three register spaces (protocol/PHY/PLL), SoC quirk flags, and the data flow for clock calculation outputs.
