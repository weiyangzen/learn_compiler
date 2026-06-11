# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-osd.h

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-osd.h`
Compile-time wrapper around OSD support. With `CONFIG_VIDEO_VIVID_OSD` it exposes real framebuffer helpers; otherwise it provides stubs (`vivid_fb_init()` returns `-ENODEV`, others no-op/default), keeping the rest of the driver source buildable without fbdev support.
