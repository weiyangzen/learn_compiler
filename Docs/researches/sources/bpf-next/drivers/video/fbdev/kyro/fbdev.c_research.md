# Research: sources/bpf-next/drivers/video/fbdev/kyro/fbdev.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/kyro/fbdev.c`
- Purpose: top-level Kyro/STG4000 PCI framebuffer driver, including mode database, mode setting, pseudo-palette management, and overlay ioctls.
- Important symbols/configuration: `kyro_modedb[]` VESA timings; global `deviceInfo`; module options `mode_option`, `nopan`, `nowrap`, `nomtrr`; helpers `kyro_dev_video_mode_set()`, `kyro_dev_overlay_create()`, `kyro_dev_overlay_viewport_set()`; fb hooks `kyrofb_check_var()`, `kyrofb_set_par()`, `kyrofb_setcolreg()`, `kyrofb_ioctl()`.
- Dependencies: PCI, fbdev core, `video/kyro.h` ioctl/timing structs, and the STG4000 helper modules.
- Integration role: maps VRAM/MMIO, initializes the core PLL, chooses a video mode, clears VRAM, registers the framebuffer, and exposes overlay control via custom ioctls.
- Risks/study notes: `deviceInfo` is global, so multi-card behavior would be unsafe. Overlay support is a singleton per device reset/mode-set. `kyrofb_check_var()` depends on timing fields already derived into `struct kyrofb_info`, so understanding mode validation requires following `fb_find_mode()` and `kyrofb_set_par()` together.
