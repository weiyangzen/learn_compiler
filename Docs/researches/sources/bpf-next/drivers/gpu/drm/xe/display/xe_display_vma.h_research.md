# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_vma.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_vma.h`
Defines xe’s minimal stand-in for `struct i915_vma`, containing a refcount, framebuffer BO pointer, optional DPT BO pointer, and GGTT node. This struct is central to framebuffer pinning paths in `xe_fb_pin.c` and initial-plane setup. Risk/study note: it is intentionally much smaller than real i915 VMA semantics, so shared code must only rely on this subset.
