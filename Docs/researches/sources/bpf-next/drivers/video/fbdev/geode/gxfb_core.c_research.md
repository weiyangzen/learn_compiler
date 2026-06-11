# Research: sources/bpf-next/drivers/video/fbdev/geode/gxfb_core.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/gxfb_core.c`
- Main fbdev PCI driver for Geode GX/GX2-style hardware; it chooses OLPC DCON vs generic mode tables, validates fb vars, maps BAR0-3, sets mode, and wires suspend/resume through `gx_powerdown()`/`gx_powerup()`.
- Important symbols/config: module params `mode_option`, `vram`, `vt_switch`; `gxfb_check_var()` allows 8/16/32bpp but caps >1280x1024 to 16bpp; `gxfb_map_video_memory()` programs `DC_GLIU0_MEM_OFFSET` after mapping framebuffer/GP/DC/VP regions.
- Risks/study notes: `gxfb_resume()` returns on `gx_powerup()` failure without `console_unlock()`, which is a visible lock-handling bug; probe never checks the return from `gxfb_check_var()` before `gxfb_set_par()`; the driver depends on firmware-emulated PCI layout exactly matching the BAR assumptions in the file header.
