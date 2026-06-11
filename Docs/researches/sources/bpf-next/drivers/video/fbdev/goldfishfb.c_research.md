# Research: sources/bpf-next/drivers/video/fbdev/goldfishfb.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/goldfishfb.c`
- Platform fbdev driver for the Goldfish virtual framebuffer; allocates a double-height DMA-coherent backing store, exposes 16bpp truecolor, supports rotation, panning, blanking, and interrupt-driven base updates.
- Important flow is `goldfish_fb_probe()` reading device geometry registers, allocating coherent memory, programming `FB_SET_BASE`/`FB_SET_ROTATION`/`FB_SET_BLANK`, and waiting for `FB_INT_BASE_UPDATE_DONE` in `goldfish_fb_pan_display()`.
- Risks/study notes: interrupt handler reads status but never explicitly acknowledges it in this file, so it depends on device semantics; `pan_display()` times out with only a log and still returns success; `check_var()` is intentionally rigid and only permits constrained rotation/pan shapes.
