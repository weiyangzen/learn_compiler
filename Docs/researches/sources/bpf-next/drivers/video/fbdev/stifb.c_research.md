# Research: sources/bpf-next/drivers/video/fbdev/stifb.c

Source group: `group-003503-f5a93eada53f`
Grouped report: `Docs/researches/groups/group-003503-f5a93eada53f_research.md`

## `sources/bpf-next/drivers/video/fbdev/stifb.c`
- Purpose: HP PARISC `fbdev` driver for STI/NGLE-family framebuffers, wrapping low-level register programming for Artist/CRX/HCRX variants and exposing standard `fb_ops`.
- Important symbols/config: `struct stifb_info` carries `fb_info`, STI ROM/device IDs, pseudo-palette, and `deviceSpecificConfig`; chipset access is mostly macro-driven (`READ_WORD`, `WRITE_WORD`, `SETUP_FB`, `SETUP_HW`); boot options come from `stifb_setup()` via `stifb=off` and `stifb=bpp:...`; compile-time `FALLBACK_TO_1BPP` is disabled.
- Dependencies: hard-coupled to PARISC/STI infrastructure via `<video/sticore.h>`, `sti_get_rom()`, `sti_onscreen_x/y()`, `gsc_readl/writel()`, `F_EXTEND()`, and STI region layout assumptions.
- Integration role: `stifb_init_fb()` probes supported graphics IDs, maps framebuffer/MMIO regions from STI regions, initializes mode/visual state, registers `fb_ops`, then `stifb_init_display()` performs per-chip plane, LUT, and blanking setup.
- Risks: several paths are visibly incomplete or stubbed (`ngleDepth8_ClearImagePlanes()`, `ngleDepth24_ClearImagePlanes()`, `ngleGetDeviceRomData()`), locking macros are no-ops, and `SETUP_HW()` spins on hardware status without timeout; behavior is highly register-sequence-sensitive.
- Study notes: `stifb_setcolreg()` is the clearest path for LUT programming, including the HCRX-specific `setHyperLutBltCtl()`/`START_COLORMAPLOAD()` path; `stifb_fillrect()` and `stifb_copyarea()` show the limited 2D accel interface; the long ID switch in `stifb_init_fb()` is the main compatibility matrix.
