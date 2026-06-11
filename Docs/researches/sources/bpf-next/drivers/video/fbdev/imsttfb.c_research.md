# Research: sources/bpf-next/drivers/video/fbdev/imsttfb.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/imsttfb.c`
- Purpose: PCI fbdev driver for IMS TwinTurbo boards, supporting IBM and TI TVP RAMDAC variants, mode programming, palette control, simple acceleration, and some low-level ioctls.
- Important symbols/configuration: large register enums for the display controller and both RAMDACs; `struct imstt_regvals` plus preset mode tables; `compute_imstt_regvals_*()` and `set_imstt_regvals_*()` for timing/DAC programming; fb hooks `imsttfb_check_var()`, `imsttfb_set_par()`, `imsttfb_fillrect()`, `imsttfb_copyarea()`, and `imsttfb_ioctl()`.
- Dependencies: fbdev core, PCI, optional Open Firmware and PowerMac NVRAM/macmodes glue, and direct MMIO mappings for framebuffer/controller/DAC windows.
- Integration role: self-contained driver that chooses RAMDAC-specific init paths, fills `fb_ops`, maps resources in `imsttfb_probe()`, and registers the framebuffer.
- Risks/study notes: `imsttfb_ioctl()` exposes raw register access to userspace, which is powerful but dangerous. The disabled hardware cursor block (`#if 0`) suggests incomplete/abandoned functionality. Mode programming is mostly table-driven with many fixed literals; regressions will usually be hardware-specific.
