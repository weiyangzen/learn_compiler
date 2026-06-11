# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_accel.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_accel.c`
Purpose: accelerated fbdev drawing path for copy/fill/imageblit on Matrox engines, with special handling for 4bpp packed pixels and monochrome blits. Important symbols: `matrox_cfbX_init()`, `matroxfb_copyarea()`, `matroxfb_fillrect()`, `matroxfb_imageblit()`, and low-level helpers `matrox_accel_bmove*()`, `matroxfb_1bpp_imageblit()`. Dependencies/integration: called from `matroxfb_set_par()` to install optimized `fb_ops`; uses MMIO macros/registers from `matroxfb_base.h` and pseudo-palette state from the primary driver. Risks/study notes: assumes tight coupling between pitch/opmode/MACCESS state and accelerator programming, mixes hardware and software fallback for edge-aligned 4bpp cases, and has endian/unaligned-data branches worth tracing carefully.
