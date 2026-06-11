# Research: sources/bpf-next/drivers/video/fbdev/aty/mach64_accel.c

Source group: `group-003479-5f2b44d5023f`
Grouped report: `Docs/researches/groups/group-003479-5f2b44d5023f_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/mach64_accel.c`
- Purpose: implements Mach64 2D acceleration and engine initialization for fbdev `fillrect`, `copyarea`, and `imageblit`.
- Important symbols/configuration: `aty_reset_engine()` resets GUI state and clears bus error bits; `aty_init_engine()` establishes a known 2D context (pitch, scissor, colors, mix modes, pixel width, chain mask); `rotation24bpp()` and the 24bpp branches handle the Mach64 quirk where 24bpp acceleration is driven through 8bpp engine semantics; `draw_rect()` is the primitive submit helper.
- Dependencies: consumes `par->crtc.dp_pix_width`, `dp_chain_mask`, acceleration flags, `wait_for_fifo()`, `wait_for_idle()`, and `M64_HAS(RESET_3D/HW_TRIPLE)`. Falls back to generic `cfb_*` helpers when acceleration is disabled or unsupported.
- Integration role: `atyfb_base.c` installs these functions into `fb_ops` and calls `aty_init_engine()` after mode changes when text acceleration is enabled. Engine state must match the mode produced by the CRTC/PLL path.
- Risks: heavy dependence on correct FIFO/idle sequencing; wrong 24bpp coordinate expansion or host-triple handling can corrupt rendering; the manual 1bpp-to-24bpp expansion path is intricate and alignment-sensitive; accelerated ops silently bypass to software on some mismatches, which can mask engine-state bugs.
- Study notes: start with `aty_init_engine()` to understand baseline register programming, then inspect each accelerated op’s special cases, especially overlap direction handling in `atyfb_copyarea()` and bitmap upload logic in `atyfb_imageblit()`.
