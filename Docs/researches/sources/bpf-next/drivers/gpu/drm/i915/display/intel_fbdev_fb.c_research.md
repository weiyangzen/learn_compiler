# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev_fb.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev_fb.c`
Framebuffer-object backend for fbdev: pitch alignment, stolen-vs-shmem-vs-lmem allocation policy, and `fb_info` population with physical/iomap addresses. Important symbols: `intel_fbdev_fb_pitch_align()`, `intel_fbdev_fb_prefer_stolen()`, `intel_fbdev_fb_bo_create()`, `intel_fbdev_fb_fill_info()`. Dependencies/integration: depends on GEM object creation, LMEM/stolen/shmem allocators, GGTT/VMA iomap pinning, and ww locking; risks are Meteor Lake’s forced stolen avoidance, size heuristics that reserve stolen for more important features, and iomap failures surfacing late.
