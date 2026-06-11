# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev_fb.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev_fb.h`
Declarations for fbdev framebuffer allocation/fill helpers. Important configuration: exposes the allocation preference predicate, pitch alignment helper, and BO lifecycle helpers used by `intel_fbdev.c`. Study note: ABI is narrow and implementation-specific to i915 GEM/`i915_vma`.
