# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_fbdev.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_fbdev.c`
- Purpose: fbdev emulation on top of the DRM/KMS path.
- Important symbols: module param `fbdev`, `msm_fbdev_mmap()`, `msm_fbdev_fb_destroy()`, `msm_fbdev_fb_dirty()`, and `msm_fbdev_driver_fbdev_probe()`.
- Dependencies: DRM fb-helper, PRIME mmap, MSM framebuffer/GEM helpers, and KMS VM for scanout IOVA pinning.
- Integration role: legacy console/userspace compatibility layer that allocates a simple scanout buffer, maps it to CPU, and hooks standard `fb_ops`.
- Risks: relies on the fb-helper lifecycle to release pinned/mapped resources correctly. Damage propagation only happens when clip rectangles are non-empty and framebuffer dirty callback exists.
- Study notes: the path allocates a “stolen” scanout BO when possible, falling back to a regular BO. Pitch alignment still follows MSM display rules via `align_pitch()` indirectly.
