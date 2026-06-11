# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-nec-nl8048hl11.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-nec-nl8048hl11.c`
- Purpose: SPI-driven DRM panel driver for the NEC NL8048HL11 DPI LCD.
- Important symbols: `nl8048_write()` packs 4-byte writes, `nl8048_init()` replays a long register table, and suspend/resume hooks re-enter register 2 low-power mode and fully reinitialize on resume.
- Configuration/integration: uses a single `"reset"` GPIO, SPI mode 0 with 32 bits per word, and a fixed 800x480 DPI mode with explicit bus flags.
- Runtime flow: probe sets up SPI, initializes the panel immediately, and registers it; `enable()` / `disable()` only toggle the reset GPIO; PM resume runs `spi_setup()`, clears register 2, and reruns init.
- Risks: the reset GPIO is effectively used as the panel enable line, so the naming is semantically overloaded; remove calls `drm_panel_unprepare()` even though the panel defines no `prepare`/`unprepare` hooks.
- Study notes: this is another SPI+DPI design, but unlike `panel-lg-lb035q02.c` it includes explicit PM callbacks and a more controller-like register map.
