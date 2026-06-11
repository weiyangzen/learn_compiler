# Research: sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_drv.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_drv.c`
- Purpose: platform driver entry point for ASPEED GFX: probe/load, IRQ setup, mode-config init, sysfs attributes, and DRM registration.
- Important symbols: per-SoC `aspeed_gfx_config` tables, `aspeed_gfx_load()`, `aspeed_gfx_irq_handler()`, `aspeed_gfx_probe/remove/shutdown()`, and sysfs attributes `dac_mux`/`vga_pw`.
- Dependencies/integration: integrates platform resources, reset/clock control, SCU regmap, reserved memory, DMA mask setup, DRM fbdev DMA helpers, and the simple display pipe/output constructors.
- Risks: cleanup is asymmetric in visible code: `clk_prepare_enable()` and `reset_control_deassert()` are not visibly undone in `unload/remove`. `dac_mux_store()` returns `0` on regmap update failure instead of an error code, which can hide sysfs write failures.
- Study notes: mode limits are fixed to `800x600`, matching the output helper’s no-EDID mode population.
