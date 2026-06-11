# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_fb_pin.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_fb_pin.c`
Implements framebuffer pinning and GGTT/DPT mapping for display scanout, including rotated and remapped views. Important pieces are DPT writers (`write_dpt_*`), GGTT transform writers, `__xe_pin_fb_vma_dpt()`, `__xe_pin_fb_vma_ggtt()`, VMA reuse across plane states/fbdev, BO migration/validation/pinning, and unpin logic; it depends on display framebuffer/view types, xe BO/GGTT/PM/validation APIs, and the minimal `i915_vma`. Integration role is core scanout mapping logic; risks are high here: many layout calculations are tile/page based, DPT flush is mandatory, reuse depends on bytewise `memcmp()` of view state, and some code paths still carry TODOs about sharing mappings and framebuffer-specific pin semantics.
