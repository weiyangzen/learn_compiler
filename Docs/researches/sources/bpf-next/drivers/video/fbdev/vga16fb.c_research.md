# Research: sources/bpf-next/drivers/video/fbdev/vga16fb.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/vga16fb.c`
- Purpose: Legacy EGA/VGA framebuffer driver for planar 4bpp, some VGA 8bpp/nonstd modes, and direct register-level drawing acceleration.
- Important symbols/configuration: `struct vga16fb_par` stores saved VGA state and computed CRTC values; helpers like `setmode`, `setmask`, `setsr`, `setcolor` manipulate VGA graphics controller registers; `vga16fb_check_var()` synthesizes CRTC timing/state; `vga16fb_set_par()` programs the hardware; custom `fillrect`, `copyarea`, and `imageblit` use latch/plane behavior directly.
- Dependencies: VGA/EGA IO ports and register model, `sysfb` boot data, generic cfb helpers for fallback packed-pixel paths, aperture/resource APIs.
- Integration role: Covers hardware below VESA/LFB expectations and implements both display mode programming and primitive acceleration for old VGA-style memory layouts.
- Risks: Extremely stateful direct hardware manipulation; some paths are marked with FIXME/fudge values (for example hardcoded text font height); resource sharing with vgacon/other VGA users is acknowledged but not really solved; mode support is limited to specific boot video modes.
- Study notes: Read `vga16fb_check_var()` and `vga16fb_set_par()` together: the first computes the complete CRTC image, the second commits it. The drawing helpers only make sense once the VGA latch/set-reset model is understood.
