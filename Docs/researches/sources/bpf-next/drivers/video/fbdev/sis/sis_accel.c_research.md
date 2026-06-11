# Research: sources/bpf-next/drivers/video/fbdev/sis/sis_accel.c

Source group: `group-003500-74ad07814b7c`
Grouped report: `Docs/researches/groups/group-003500-74ad07814b7c_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/sis_accel.c`
- Purpose: fbdev 2D acceleration implementation for fill/copy/sync operations on SiS 300 and 315-family engines.
- Important symbols: ROP translation tables `sisALUConv` and `sisPatALUConv`, reduced fbdev ROP mapping `myrops`, engine-specific setup/subsequent helpers for screen-to-screen copy and solid fill, exported hooks `fbcon_sis_fillrect`, `fbcon_sis_copyarea`, `fbcon_sis_sync`, plus init/sync wrappers.
- Dependencies: relies heavily on MMIO macros from `sis_accel.h`, shared driver state from `struct sis_video_info`, Linux fbdev helpers `cfb_fillrect`/`cfb_copyarea`, and compile-time engine selection via `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`.
- Integration role: plugs into the fbdev acceleration API and dispatches to the proper engine path using `ivideo->sisvga_engine`, with software fallbacks when acceleration is unavailable.
- Behavior details: clips requested rectangles to virtual resolution, translates pseudo-palette colors for 16/32bpp fills, handles overlapping blits differently on 300 vs 315, and adjusts base addresses when Y coordinates exceed a 2048-line hardware range.
- Risks: `myrops` collapses almost all fbdev raster ops to copy/invert-like defaults rather than a full mapping; hardware command submission depends on correct `video_linelength`, `video_offset`, and `DstColor`; busy-wait sync is immediate and unconditional after each accelerated op.
- Study notes: the 315 overlap logic is a key difference from the 300 path; it compensates for hardware auto-direction failing when the code rewrites source/destination base addresses.
