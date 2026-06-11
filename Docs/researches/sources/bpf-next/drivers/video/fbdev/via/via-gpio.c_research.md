# Research: sources/bpf-next/drivers/video/fbdev/via/via-gpio.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via-gpio.c`
Purpose: exposes selected VIA display-side GPIO pins as a Linux gpiochip and restores them on resume. Important symbols: `struct viafb_gpio`, the static `viafb_all_gpios[]` catalog, gpiochip callbacks (`via_gpio_set/get/dir_*`), enable/disable helpers, lookup table for `"viafb-camera"`, and platform driver probe/remove. Dependencies/integration: consumes `struct viafb_dev` from platform data set by `via-core.c`; uses low-level `via_read_reg`/`via_write_reg*`; PM ties into `viafb_pm_register()`. Risks/study notes: active GPIO list is inferred from core port configuration, so misconfigured `via_port_cfg` can silently hide pins; ports are enabled in pairs, reflecting hardware coupling rather than per-line control.
