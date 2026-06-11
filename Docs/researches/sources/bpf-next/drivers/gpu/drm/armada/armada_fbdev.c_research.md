# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_fbdev.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_fbdev.c`
fbdev emulation probe path for Armada: allocates a private GEM-backed dumb buffer, forces linear backing/mapping, wraps it in an Armada framebuffer, and fills `fb_info`/helper ops. Important symbols are `armada_fbdev_fb_destroy()` and `armada_fbdev_driver_fbdev_probe()`. Risks/study notes: this path assumes successful CPU mapping of private GEM memory and inherits the driver’s custom pitch policy via `armada_pitch()`.
