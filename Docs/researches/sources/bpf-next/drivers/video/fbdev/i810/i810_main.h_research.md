# Research: sources/bpf-next/drivers/video/fbdev/i810/i810_main.h

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/i810/i810_main.h`
- Purpose: shared interface for the i810 fbdev submodules.
- Important symbols: common timing/accel prototypes; `flush_cache()` as `wbinvd` on x86; `IS_DVT` compile-time selector choosing discrete timings unless `CONFIG_FB_I810_GTF` is enabled.
- Dependencies: ties together `i810_main.c`, timing backends, accel code, and optional I2C helpers.
- Integration role: central boundary between the monolithic main driver and the timing/accel helpers.
- Risks/study notes: `flush_cache()` is a full cache write-back/invalidate and is expensive/global. `IS_DVT` is inverted relative to `CONFIG_FB_I810_GTF`, so the name can mislead while tracing build-time behavior.
