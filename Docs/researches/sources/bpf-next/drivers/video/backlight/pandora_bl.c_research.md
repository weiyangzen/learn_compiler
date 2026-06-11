# Research: sources/bpf-next/drivers/video/backlight/pandora_bl.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/pandora_bl.c`
Purpose: Pandora-specific backlight driver that drives a TWL4030 PWM output feeding a TPS61161 LED driver. The core path is `pandora_backlight_update_status()`, which clamps user brightness into a hardware-supported `[MIN_VALUE, MAX_VALUE]` window and sequences PWM clock/output enable/disable with `twl_i2c_*()` accesses.

Important symbols/config: `MIN_VALUE`, `MAX_VALUE`, `MAX_USER_VALUE`, and `struct pandora_private { old_state; }` implement the off/on transition policy, including the “start at max duty to calibrate” quirk and a post-enable `usleep_range()` to avoid accidental one-wire digital-mode detection. Integration is via a simple `platform_driver` named `"pandora-backlight"` and the Linux backlight core with `BL_CORE_SUSPENDRESUME`.

Dependencies/risks/study notes: depends on the TWL MFD/I2C register API and the generic backlight class. Probe programs PWM period/phase, registers the backlight, sets default full brightness, then muxes the pin to PWM. All `twl_i2c_read_u8()` / `write_u8()` results are ignored, so I/O failures would silently desynchronize software state from hardware.
