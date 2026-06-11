# Research: sources/bpf-next/drivers/video/fbdev/via/viafbdev.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/viafbdev.c`
Purpose: main fbdev frontend for the VIA driver: module parameters, mode parsing, framebuffer allocation/registration, fb_ops, ioctl dispatch, procfs knobs, I2C aux probing, and PM hook registration. Important symbols: global config vars (`viafb_mode`, `viafb_bpp`, `viafb_active_dev`, etc.), `supported_odev_map`, `viafb_check_var()`, `viafb_set_par()`, rendering ops (`fillrect/copyarea/imageblit/cursor`), giant `viafb_ioctl()` switch, procfs output-device control, `via_fb_pci_probe/remove()`, and boot/module option parsing in `viafb_setup()/viafb_init()`. Dependencies/integration: sits atop `via-core.c`’s mapped `viafb_dev`, uses `via_aux`, `via_i2c`, LCD/DVI helpers, modesetting, acceleration hooks, and global state from `global.h`; this is the functional center of the VIA fbdev stack. Risks/study notes: very stateful and global-variable heavy; ioctl interface is explicitly warned unstable; dual-fb/SAMM, procfs live register tuning, and varied boot parameters create many interdependent configuration paths worth tracing carefully.
