# Research: sources/bpf-next/drivers/video/fbdev/valkyriefb.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/valkyriefb.c`
- Purpose: Legacy PowerMac/Mac Valkyrie framebuffer driver that programs the display controller directly for selected Apple video modes and color depths.
- Important symbols/configuration: `struct fb_info_valkyrie` owns mapped framebuffer/MMIO and pseudo-palette; `valkyrie_var_to_par()` validates requested mode; `valkyriefb_set_par()` writes timing/depth/clock registers; `valkyrie_choose_mode()` chooses defaults from monitor sense and NVRAM; boot options parse `vmode:` and `cmode:`.
- Dependencies: `macmodes.h` for `mac_var_to_vmode`/`mac_vmode_to_var`, `valkyriefb.h` for register/mode tables, NVRAM, ADB/CUDA for clock programming, OF address lookup on non-`CONFIG_MAC`, and direct MMIO/IO register access.
- Integration role: Provides a platform-specific fbdev driver for old Macintosh hardware, converting generic `fb_var_screeninfo` requests into a small set of known Valkyrie register presets and handling CLUT updates/blanking.
- Risks: Cleanup is incomplete in the visible code path: no `module_exit`/remove hook, and the init failure path does not visibly `release_mem_region()` after `request_mem_region()` succeeds; mode support is narrow (8/16 bpp only, no virtual panning); physical addresses are hardcoded on `CONFIG_MAC`.
- Study notes: Follow `valkyriefb_init()` -> `valkyrie_choose_mode()` -> `valkyrie_init_info()`/`valkyrie_init_fix()` -> `valkyriefb_set_par()`. `read_valkyrie_sense()` and `set_valkyrie_clock()` are the hardware-specific pieces worth isolating first.
