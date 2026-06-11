# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gem.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem.h`
Purpose and integration: public GEM-private header for the subset. It declares GEM init/open/unbind/GGTT pin/runtime suspend/driver lifecycle functions and defines debug/trace macros and unbind flag bits.

Important symbols/config: `I915_GEM_GPU_DOMAINS` composes GPU cache domains; `I915_GEM_OBJECT_UNBIND_*` flags match `i915_gem_object_unbind()` behavior; `GEM_BUG_ON`, `GEM_WARN_ON`, and trace helpers compile differently under `CONFIG_DRM_I915_DEBUG_GEM` and `CONFIG_DRM_I915_TRACE_GEM`; `GEM_QUIRK_PIN_SWIZZLED_PAGES` is a feature quirk used by madvise logic.

Risks and study notes: many assertions vanish or degrade to compile-time-only validation outside debug configs. When reading call sites, always account for config-dependent diagnostics.
