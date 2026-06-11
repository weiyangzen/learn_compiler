# Research: sources/bpf-next/drivers/gpu/drm/xe/display/intel_fbdev_fb.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/intel_fbdev_fb.c`
Implements fbdev framebuffer BO policy, creation/destruction, and `fb_info` population for xe. Important behavior includes page-size pitch alignment, stolen-memory preference policy (`intel_fbdev_fb_prefer_stolen()`), BO creation via `xe_bo_create_pin_map_novm()`, and `smem_start` derivation from stolen offsets or BAR2 plus GGTT address; it depends on xe BO/stolen manager/WA infrastructure. Integration role is the legacy fbdev fallback path; visible risk is the FIXME about over-aligned stride and pin-count underflow if changed, plus the fallback to “fictional” `smem_start=0` for system memory BOs.
