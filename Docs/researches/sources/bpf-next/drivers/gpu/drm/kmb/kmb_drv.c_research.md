# Research: sources/bpf-next/drivers/gpu/drm/kmb/kmb_drv.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/kmb/kmb_drv.c`
Purpose: top-level platform/DRM driver for KeemBay display. Key symbols: clock setup in `kmb_initialize_clocks()`, MMIO mapping in `kmb_map_mmio()`, hardware bring-up in `kmb_hw_init()`, main IRQ path `handle_lcd_irq()`, probe/remove/PM entry points, and mode-config setup in `kmb_setup_mode_config()`. Dependencies: syscon/regmap for MSSCAM routing, reserved-memory support, DRM mode config/fbdev/poll/vblank helpers, and DSI helper functions from `kmb_dsi.c`. Integration role: owns device lifetime, IRQ install/uninstall, bridge-host bring-up ordering, runtime suspend/resume, and DRM registration. Risks/study notes: several helper return values are ignored or collapsed to `-1`; `kmb_initialize_clocks()` calls `kmb_dsi_clk_init()` but does not check its result; DSI host/bridge probing is deliberately split with `-EPROBE_DEFER`, so sequencing matters.
