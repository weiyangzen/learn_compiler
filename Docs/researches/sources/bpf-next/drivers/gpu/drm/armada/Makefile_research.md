# Research: sources/bpf-next/drivers/gpu/drm/armada/Makefile

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/Makefile`
Build manifest for the Armada DRM module. It always links the core CRTC/driver/GEM/framebuffer/overlay/plane/trace logic plus `armada_510.o`, and conditionally adds debugfs/fbdev support. Study note: only the 510 variant object is listed in this subset, so variant expansion would start here.
