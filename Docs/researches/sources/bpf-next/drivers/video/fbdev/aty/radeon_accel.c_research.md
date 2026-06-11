# Research: sources/bpf-next/drivers/video/fbdev/aty/radeon_accel.c

Source group: `group-003479-5f2b44d5023f`
Grouped report: `Docs/researches/groups/group-003479-5f2b44d5023f_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/radeon_accel.c`
- Purpose: 2D acceleration support for `radeonfb`, not Mach64. Implements fill, copy, sync, engine reset, and engine init around Radeon MMIO registers.
- Important symbols/configuration: `radeon_fixup_offset()` is the key safety workaround that re-syncs engine pitch/offset registers with `MC_FB_LOCATION`; `radeonfb_prim_fillrect()` and `radeonfb_prim_copyarea()` emit the raw 2D commands; `radeonfb_fillrect()`/`copyarea()` clamp to virtual bounds and fall back when HW accel is disabled; `radeonfb_engine_reset()` and `radeonfb_engine_init()` restore the 2D engine after state loss or takeover by X.
- Dependencies: relies on `radeonfb.h` macros/types (`OUTREG`, `INREG`, `OUTPLL`, `radeon_fifo_wait`, `radeon_engine_idle`, chipset predicates like `IS_R300_VARIANT`). Uses generic `cfb_*` helpers for software fallback.
- Integration role: separate Radeon lineage in the same directory. It mirrors the Mach64 acceleration role but for `struct radeonfb_info` and Radeon register blocks.
- Risks: the offset-fixup workaround exists because stale engine offsets can DMA into the wrong address range; reset flows differ between R300 and earlier chips; imageblit is intentionally unaccelerated here, which avoids one class of bugs but limits parity with other ops.
- Study notes: read `radeon_fixup_offset()` first because it explains the central firmware/X interaction hazard. Then inspect engine init/reset to see which registers all accelerated paths assume are preconfigured.
