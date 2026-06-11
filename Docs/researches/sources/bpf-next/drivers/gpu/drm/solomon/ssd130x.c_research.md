# Research: sources/bpf-next/drivers/gpu/drm/solomon/ssd130x.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/solomon/ssd130x.c`
Purpose: large reusable DRM core for SSD130x/132x/133x OLED families, covering variant defaults, property parsing, regulator/PWM/reset/backlight control, family-specific init sequences, atomic update/clear paths, format conversion, and exported `probe/remove/shutdown`. Important symbols include `ssd130x_variants`, `ssd130x_init/ssd132x_init/ssd133x_init`, family-specific plane helper tables, and update helpers for mono, gray, and RGB332 output; dependencies span regmap, regulators, PWM, GPIO, backlight, and DRM shmem/shadow-plane helpers, and the integration role is the behavior engine used by both I2C and SPI frontends. Visible risks: `ssd130x_power_off()` unconditionally disables/puts `pwm`, which is unsafe for non-PWM variants, and several update paths ignore low-level write return values.
