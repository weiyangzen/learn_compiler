# Research: sources/bpf-next/drivers/video/fbdev/mb862xx/Makefile

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mb862xx/Makefile`
Build manifest for the Fujitsu MB862xx fbdev driver. It always builds `mb862xxfbdrv.o` and `mb862xxfb_accel.o` into `mb862xxfb.o`, and conditionally pulls in `mb862xx-i2c.o` under `CONFIG_FB_MB862XX_I2C`; study note: this shows the driver is split into core/device bring-up, 2D acceleration, and optional adapter-backed I2C support.
