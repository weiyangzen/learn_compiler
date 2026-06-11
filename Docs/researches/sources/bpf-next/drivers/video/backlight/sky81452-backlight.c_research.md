# Research: sources/bpf-next/drivers/video/backlight/sky81452-backlight.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/sky81452-backlight.c`
Purpose: Skyworks SKY81452 backlight driver that programs brightness/current-sink enables over regmap and exposes fault/open/short diagnostics via sysfs. `sky81452_bl_update_status()` writes brightness to `REG0` and enables/disables sink channels through `REG1`.

Important symbols/config: `struct sky81452_bl_platform_data`, `sky81452_bl_parse_dt()`, `sky81452_bl_init_device()`, and the manual sysfs attributes `enable`, `open`, `short`, and `fault`. DT properties include `skyworks,ignore-pwm`, `skyworks,dpwm-mode`, `skyworks,phase-shift`, `led-sources`, `skyworks,short-detection-threshold-volt`, and `skyworks,current-limit-mA`.

Dependencies/integration role: depends on regmap, GPIO descriptors, OF parsing, and the backlight class. Probe parses config, initializes `REG2`, registers the backlight, then creates a custom sysfs attribute group.

Risks/study notes: the DT-parsed `pdata` is local to probe, but `sky81452_bl_update_status()` and `sky81452_bl_remove()` later fetch platform data from the device, so the DT path looks internally inconsistent. `led-sources` parsing uses `while (--num_entry)`, which can skip element 0 and mishandle single-entry arrays. The sysfs string-building code is older style (`sprintf`/`strcat`) and worth reviewing if touched.
