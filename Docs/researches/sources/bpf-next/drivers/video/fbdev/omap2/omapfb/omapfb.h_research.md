# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb.h

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb.h`
- Purpose: internal contract for the OMAP fbdev driver family.
- Important symbols/configuration: `DBG` debug macro gated by `CONFIG_FB_OMAP2_DEBUG_SUPPORT`; `FB2OFB`; `OMAPFB_MAX_OVL_PER_FB`; core structs `omapfb2_mem_region`, `omapfb_info`, `omapfb_display_data`, `omapfb2_device`; inline helpers for display lookup, device locking, overlay enable, and memory-region locking.
- Dependencies: rwsems, DMA types, DSS public headers.
- Integration role: shared state and helper surface for `omapfb-main.c`, `omapfb-sysfs.c`, and other omitted translation units such as ioctl/update-mode handling.
- Risks: fixed-size arrays (`fbs[10]`, `displays[10]`, `overlays[10]`) constrain scalability; `fb2display()` assumes the first attached overlay defines the display; `get_display_data()` and some callers use `BUG()` on invariants instead of recoverable errors.
- Study notes: `omapfb_get_mem_region()`/`omapfb_put_mem_region()` are the central locking API; `lock_count` and `map_count` are diagnostic/runtime guards used throughout the implementation.
