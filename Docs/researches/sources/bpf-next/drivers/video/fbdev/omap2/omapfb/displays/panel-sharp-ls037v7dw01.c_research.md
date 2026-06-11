# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-sharp-ls037v7dw01.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-sharp-ls037v7dw01.c`
Purpose: DPI panel driver for Sharp LS037V7DW01 with regulator and multiple board-control GPIOs.

Important symbols/configuration: `sharp_ls_timings` define 480x640 mode; probe acquires `envdd` regulator and GPIOs for reset, enable/init, and mode/orientation (`mo`, `lr`, `ud`); enable powers regulator, enables DPI source, waits, then releases reset and asserts init; disable reverses that with required delays.

Dependencies/integration role: OF-only DSS display registration; proxies timings and enablement to upstream DPI source while sequencing board controls locally.

Risks: helper `sharp_ls_get_gpio_of()` ignores its `val` argument and always requests `GPIOD_OUT_LOW`, so intended default-output semantics are not expressed; orientation/mode GPIOs are acquired but never explicitly driven in visible code; regulator disable is called unconditionally on enable failure path.

Study notes: compared with simpler DPI panels, this one shows richer board-level sideband control but still no command bus.
