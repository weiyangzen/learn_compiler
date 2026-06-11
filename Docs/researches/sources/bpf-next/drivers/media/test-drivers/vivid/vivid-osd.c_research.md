# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-osd.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-osd.c`
Framebuffer/OSD support for overlay testing. It allocates a fixed 720x576x16bpp backing store, registers a minimal `fb_info`, exposes `vivid_fb_clear()` and `vivid_fb_green_bits()`, and supplies lightweight `fb_ops` for mode validation, palette updates, pan/display, blanking, and `FBIOGET_VBLANK`; the clear path paints a 16-color tiled test pattern in RGB555 or RGB565. Dependencies include Linux fbdev, framebuffer registration, and the capture loopback/overlay path that reads `video_vbase`. Study note: this is intentionally a test-driver framebuffer, so things like `virt_to_phys()` and simplified blanking/vblank semantics are emulation rather than hardware-faithful behavior.
