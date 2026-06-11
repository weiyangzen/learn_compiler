# Research: sources/bpf-next/drivers/video/fbdev/i810/i810_gtf.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/i810/i810_gtf.c`
- Purpose: non-discrete timing path using computed VGA register fields plus watermark lookup tables derived from XFree86.
- Important symbols: `i810_wm_*_*[]` tables map pixel-clock buckets to FIFO/watermark register values; `i810fb_encode_registers()` computes CRTC fields from `fb_var_screeninfo`; `i810_get_watermark()` chooses the nearest watermark entry by clock and memory frequency.
- Dependencies: uses MMIO access to read `CR11` for reserved bits, and shares fb/par/register structs with the rest of the i810 driver.
- Integration role: selected when `CONFIG_FB_I810_GTF` is enabled; `i810_main.c` uses this implementation through the common prototypes in `i810_main.h`.
- Risks/study notes: `round_off_xres()`, `round_off_yres()`, and `i810fb_fill_var_timings()` are empty here, so validation/normalization must come from elsewhere. Watermark selection uses nearest frequency, not ceiling/floor semantics. Timing math is integer-only and tightly coupled to VGA register encodings.
