# Research: sources/bpf-next/drivers/video/fbdev/i810/i810_accel.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/i810/i810_accel.c`
- Purpose: Intel 810/815 fbdev acceleration path. It wraps BLT engine ringbuffer programming for `fillrect`, `copyarea`, `imageblit`, sync, front-buffer pan/load, and ring initialization.
- Important symbols: `i810fb_rop[]` maps fb ROPs to hardware ROPs; `PUT_RING` appends dwords to the instruction ring; `wait_for_space()` and `wait_for_engine_idle()` are the core lockup detectors; `source_copy_blit()`, `color_blit()`, and `mono_src_copy_imm_blit()` encode specific BLT packets.
- Dependencies: relies on MMIO helpers/macros from `i810_regs.h`/`i810.h`, runtime state in `struct i810fb_par`, and generic fb fallbacks `cfb_*` when accel is disabled, locked up, or unsupported (`depth == 4` for several ops).
- Integration role: `i810fb_set_par()` in `i810_main.c` enables the accel flags; public entry points here are wired into `fb_ops`. `i810fb_load_front()` is used by panning.
- Risks/study notes: all waits are polling loops; on lockup the code permanently marks `LOCKUP` and degrades `pixmap.scan_align`. BLTs use framebuffer physical addresses (`smem_start`) directly. `i810fb_imageblit()` has hand-rolled bitmap padding/alignment logic worth re-checking when debugging glyph corruption.
