# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_panic.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_panic.c`
Purpose: adapts i915 GEM panic-buffer support to the display panic interface. Key symbols: `intel_panic_alloc()`, `intel_panic_setup()`, `intel_panic_finish()`, and exported `i915_display_panic_interface`. Dependencies/integration: wraps `i915_gem_object_*panic*` helpers and extracts the framebuffer GEM object plus `panic_tiling` from `intel_framebuffer`. Study note: this file is intentionally thin glue; the real panic-safe memory handling lives in GEM code not shown here.
