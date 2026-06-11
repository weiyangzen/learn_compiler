# Research: sources/bpf-next/drivers/video/fbdev/savage/Makefile

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/savage/Makefile`
- Purpose: Kbuild wiring for the Savage fbdev driver family.
- Important configuration: `CONFIG_FB_SAVAGE` always builds `savagefb_driver.o`; `CONFIG_FB_SAVAGE_I2C` adds DDC support from `savagefb-i2c.o`; `CONFIG_FB_SAVAGE_ACCEL` adds 2D acceleration from `savagefb_accel.o`.
- Integration/study note: this file shows the driver is intentionally split into probe/modeset core, optional I2C EDID, and optional acceleration. Any code-path analysis should account for those compile-time feature gates.
