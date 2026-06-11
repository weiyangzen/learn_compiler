# Research: sources/bpf-next/drivers/video/backlight/ep93xx_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/ep93xx_bl.c`
Minimal MMIO-backed backlight driver for EP93xx SoCs that writes PWM brightness/count directly to a shared register block. Important symbols are `EP93XX_MAX_COUNT`, `ep93xxbl_set()`, and the probe comment explaining why `request_mem_region()` is intentionally skipped because the framebuffer driver shares the region. Dependencies are platform MEM resources, `devm_ioremap()`, and generic backlight PM hooks. Risk/study note: coexistence with the framebuffer relies on an external assumption that only this driver touches the brightness register.
