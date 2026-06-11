# Research: sources/bpf-next/drivers/leds/leds-is31fl32xx.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-is31fl32xx.c`
Purpose: generic I2C driver for the IS31FL32xx family with chip-specific register maps, optional reset/shutdown hooks, DT-defined channels, and 8-bit or 12-bit brightness writes. Important symbols are `struct is31fl32xx_chipdef`, `is31fl32xx_brightness_set()`, the reset/shutdown helpers for special variants (`3216`, `3293`), and `is31fl32xx_init_regs()`. Dependencies are I2C SMBus byte writes, OF child nodes with `reg`, optional `issi,22khz-pwm`, and LED classdev registration. Integration role: configures all hardware channels once, then exposes only DT-declared channels; risks include per-probe allocation sized only for active child count, current-limit math in `is31fl3293_reset()` using `max()` where a clamp likely belongs, and no explicit locking because it relies on I2C serialization.
