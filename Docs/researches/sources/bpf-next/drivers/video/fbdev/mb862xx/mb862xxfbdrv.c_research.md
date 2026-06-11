# Research: sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfbdrv.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfbdrv.c`
Main MB862xx framebuffer driver covering mode validation, mode programming, panning, blanking, custom ioctls, sysfs register dumps, interrupts, and both platform (`CONFIG_FB_MB862XX_LIME`) and PCI (`CONFIG_FB_MB862XX_PCI_GDC`) probe/remove flows. Important symbols are `mb862xxfb_check_var`, `mb862xxfb_set_par`, `mb862xxfb_ioctl`, `mb862xxfb_init_fbinfo`, SoC/PCI init helpers (`mb862xx_gdc_init`, `coralp_init`, `carmine_init`), and driver registration in `mb862xxfb_init()`; it depends on the register map, accel/I2C helpers, OF/PCI subsystems, and fbdev core. Risks/study notes: `mb862xxfb_check_var()` appears to test pitch divisibility using `fbi->var` instead of the candidate `var`, and `mb862xxfb_ioctl()` dereferences `arg` directly for `MB862XX_L1_ENABLE`/`MB862XX_L1_CAP_CTL` instead of copying from userspace, both of which are visible correctness/safety concerns.
