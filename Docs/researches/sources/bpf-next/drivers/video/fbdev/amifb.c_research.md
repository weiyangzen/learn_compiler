# Research: sources/bpf-next/drivers/video/fbdev/amifb.c

Source group: `group-003477-08a84b3bdfd6`
Grouped report: `Docs/researches/groups/group-003477-08a84b3bdfd6_research.md`

## `sources/bpf-next/drivers/video/fbdev/amifb.c`
Purpose: very full-featured framebuffer driver for Amiga native chipsets (OCS/ECS/AGA). It implements mode validation/translation, Copper list construction, hardware cursor support, vertical blank interrupt handling, blanking, panning/wrapping, and software raster ops specialized for Amiga planar/interleaved memory.

Important symbols/configuration:
- Compile-time chipset availability is controlled by `CONFIG_FB_AMIGA_OCS/ECS/AGA`; runtime helpers `IS_OCS/IS_ECS/IS_AGA` dispatch behavior based on detected hardware.
- `struct amifb_par` is the core mode/programming state: logical geometry, cursor state, bitplane pointers/modulos, display window parameters, sync/blank registers, and AGA fetch mode.
- `ami_decode_var()` is the central validator/translator from generic fbdev timings to Amiga hardware fields; it also decides whether smooth xpan/ywrap remain possible.
- `ami_encode_var()` reverses that mapping back into `fb_var_screeninfo`.
- `ami_update_par()`, `ami_build_copper()`, `ami_rebuild_copper()`, `ami_init_display()`, and `ami_update_display()` manage display DMA pointers and Copper programs.
- Cursor API is private and legacy: `FBIOGET_FCURSORINFO`, `FBIOPUT_VCURSORINFO`, `FBIOGET_CURSORSTATE`, `FBIOPUT_CURSORSTATE`.
- Software acceleration paths are custom: `bitcpy*`, `bitfill32`, `bitxor32`, `amifb_fillrect`, `amifb_copyarea`, `amifb_imageblit`, with `c2p_planar()` for chunky-to-planar conversion.

Dependencies:
- Deeply tied to Amiga hardware headers and globals: `asm/amigahw.h`, `asm/amigaints.h`, `amiga_chipset`, `amiga_vblank`, `amiga_chip_alloc/free`, `amiga_audio_min_period`, `amiga_custom`, `ZTWO_*`.
- Relies on fbdev core plus Amiga platform IRQ/Copper DMA facilities.
- Uses `c2p.h` for planar conversion.

Integration role:
- Registered as a platform driver `"amiga-video"` via `module_platform_driver_probe()`, so it probes once and is not intended for hotplug/unbind.
- Kconfig suboptions choose which Amiga chipsets the same source supports; runtime logic then adjusts capabilities and default modes.

Risks:
- Very stateful interrupt-driven design: `do_vmode_full`, `do_vmode_pan`, `do_blank`, `do_cursor`, `is_blanked`, `currentcop` are global/static and implicitly synchronized by VBlank/Copper behavior.
- Hardware-specific cursor ioctls are nonstandard and only meaningful for this driver.
- Comments acknowledge historical complexity and hardware timing fragility; mode translation is full of chipset-dependent constraints and magic thresholds.
- Some inline assembly fast paths are `__mc68000__`-specific; alternate C paths exist but hardware validation matters.

Study notes:
- The key conceptual path is generic fb mode -> `ami_decode_var()` -> Copper/display register state -> VBlank interrupt applying latched changes.
- The long header comment is not fluff; it explains the timing model and DMA/fetch constraints that the rest of the file directly encodes.
