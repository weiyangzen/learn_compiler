# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_maven.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_maven.c`
Implements the older external Maven TV-out path as an I2C driver plus a `matrox_altout` backend, handling PAL/NTSC/monitor modes, timing generation, and runtime controls like brightness, gamma, hue, test output, and deflicker. Important symbols are `maven_controls`, `maven_data`, low-level I2C register helpers, `matroxfb_mavenclock()`/`DAC1064_calcclock()`, large template initializers in `maven_init_TVdata()`, timing generation in `maven_compute_timming()`, and probe/remove glue via `module_i2c_driver`; dependencies include Linux I2C/SMBus, Matrox timing structs, PLL helpers, and shared `matroxfb_misc` utilities. Risks/study notes: the file mixes protocol logic with large magic register scripts, uses hardware-version branches (`MGATVO_B`/`C`), and several comments explicitly signal uncertainty, so this area is best studied alongside register traces and mode-setting call paths.
