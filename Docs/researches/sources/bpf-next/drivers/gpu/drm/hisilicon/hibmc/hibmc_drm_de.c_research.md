# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_de.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_de.c`
- Purpose: implements the basic display engine/CRTC/primary-plane path for Hibmc non-DP scanout programming.
- Important symbols/config: fixed PLL table keyed by `hdisplay`/`vdisplay`; plane check forbids scaling, negative positions, and non-128-byte-aligned stride; mode validation also hard-restricts refresh to ~60 Hz and table-listed resolutions.
- Dependencies: DRM atomic helpers, GEM VRAM helper, Hibmc register macros, power/current gate helpers from `hibmc_drm_drv.c`.
- Integration role: creates the sole CRTC and primary plane used by both VGA and DP encoders; programs CRT timing, framebuffer base/stride, DPMS, gamma LUT, and vblank IRQ mask.
- Risks/study notes: PLL selection ignores exact pixel clock beyond resolution table; `format_pll_reg()` builds a register from zeroed PLL fields and appears to rely on later `display_ctrl_adjust()` writes for actual clocking; stride and visible-region checks are strict and may reject otherwise valid fb layouts.
