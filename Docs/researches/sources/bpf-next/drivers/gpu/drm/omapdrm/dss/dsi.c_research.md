# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dsi.c

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dsi.c`
- Purpose: main OMAP MIPI DSI host/bridge driver. It owns register access, IRQ dispatch, PLL/CIO/protocol bring-up, VC packet I/O, display update flow, DRM bridge hooks, and platform/component lifecycle.
- Important symbols: `dsi_write_reg`/`dsi_read_reg`, `wait_for_bit_change`, ISR registration helpers, `omap_dsi_irq_handler`, `dsi_pll_enable`/`dsi_cio_init`/`dsi_proto_config`, `_omap_dsi_host_transfer`, `dsi_update_channel`, `__dsi_calc_config`, `dsi_bridge_*`, `omap_dsi_host_ops`, `omap_dsihw_driver`.
- Dependencies: Linux PM/runtime IRQ/regulator/gpio/regmap/component APIs; DRM MIPI DSI, bridge, panel APIs; DSS/DISPC helpers from `dss.h`/`omapdss.h`; register layout and state structs from `dsi.h`.
- Integration role: sits between MIPI DSI peripherals (`mipi_dsi_host`) and OMAP DSS/DRM output plumbing (`omap_dss_device`, `drm_bridge`). It also programs DSS clock source selection and DISPC timings during mode set / enable.
- Configuration surface: SoC-specific `dsi_of_data` tables select model, PLL limits, lane count behavior, pad muxing style, and quirks such as `DSI_QUIRK_PLL_PWR_BUG`, `DSI_QUIRK_GNQ`, `DSI_QUIRK_PHY_DCC`. DT endpoint `lanes` property drives lane mapping/polarity.
- Risks: many synchronous polling loops and `BUG()`/`WARN_ON()` paths; multiple delayed works/timers/IRQs can interact with enable/disable and TE handling; hard-coded timeouts and several “XXX/TODO/HACK” comments indicate fragile hardware sequencing; `dsi_bus_is_locked()` peeks at semaphore internals.
- Study notes: trace these paths first: attach (`omap_dsi_host_attach`) -> mode calc (`__dsi_calc_config`) -> enable (`dsi_enable`/`dsi_enable_video_output`), and command I/O (`omap_dsi_host_transfer` -> `_omap_dsi_host_transfer` -> VC send/read helpers). For command-mode screen updates, also follow `_dsi_update` and framedone/TE callbacks.
