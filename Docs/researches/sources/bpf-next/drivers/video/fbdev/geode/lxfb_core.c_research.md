# Research: sources/bpf-next/drivers/video/fbdev/geode/lxfb_core.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/lxfb_core.c`
- Top-level Geode LX fbdev PCI driver; handles mode database selection, runtime options (`mode_option`, `noclear`, `nopanel`, `nocrt`, `vram`, `vt_switch`), BAR mapping, output selection, and framebuffer registration.
- Key path is `lxfb_probe()` → `lxfb_map_video_memory()` → output mask setup in `par->output` → `fb_find_mode()` → `lxfb_check_var()`/`lxfb_set_par()`; hardware programming is delegated to `lx_set_mode()`, `lx_set_palette_reg()`, and `lx_blank_display()`.
- Risks/study notes: `lxfb_resume()` has the same missing-`console_unlock()` error path as `gxfb_resume()`; probe allows `nopanel` and `nocrt` to disable all outputs with no guard; framebuffer mapping uses plain `ioremap()` rather than WC mapping, which may matter for performance but not correctness.
