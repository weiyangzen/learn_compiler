# Research: sources/bpf-next/drivers/video/fbdev/mmp/fb/mmpfb.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/fb/mmpfb.c`
Framebuffer frontend for the MMP display framework: it maps fbdev pixel formats to MMP overlay formats, selects a mode from the path’s modelist, allocates coherent framebuffer memory, and programs overlay window/address state through exported `mmp_*` helpers. Key symbols are `var_to_pixfmt`, `pixfmt_to_var`, `mmpfb_set_par`, `mmpfb_pan_display`, `modes_setup`, and `mmpfb_probe`; dependencies include `video/mmp_disp.h`, the core path/overlay framework, DMA-coherent memory, and platform-provided `mmp_buffer_driver_mach_info`. Risks/study notes: `mmpfb_check_var()` rejects 8bpp outright even though pseudocolor handling exists elsewhere, and the visible file has probe/init but no remove path, so teardown is not shown here.
