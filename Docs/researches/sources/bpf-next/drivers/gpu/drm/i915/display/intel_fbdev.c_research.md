# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev.c`
Implements DRM fbdev emulation glue for i915: reuse a BIOS framebuffer when possible, otherwise allocate one, pin it into GGTT, expose mmap/suspend/pan/blank ops, and invalidate the frontbuffer on fbcon-visible changes. Important symbols: `struct intel_fbdev`, `intel_fbdev_driver_fbdev_probe()`, `intel_fbdev_init_bios()`, `intel_fbdev_setup()`, and the `fb_ops`/`drm_fb_helper_funcs` tables. Dependencies/integration: sits between `drm_fb_helper`, Intel framebuffer objects/VMAs, runtime PM, and frontbuffer invalidation; risks are leaked VMA pinning by design on destroy, BIOS fb suitability checks, and stolen-backed buffers needing explicit zeroing on resume.
