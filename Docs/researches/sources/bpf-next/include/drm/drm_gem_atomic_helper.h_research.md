# Research: sources/bpf-next/include/drm/drm_gem_atomic_helper.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_gem_atomic_helper.h`
Provides atomic plane helpers for GEM-backed scanout, especially shadow-buffered planes. Key APIs are `drm_gem_plane_helper_prepare_fb()`, the `drm_shadow_plane_state` extension, shadow-state reset/dup/destroy helpers, begin/end framebuffer access helpers, and convenience macros wiring standard plane/simple-display-pipe function tables. It depends on `iosys_map`, plane state, format helpers, and simple display pipe APIs. Integration role is to extend plane state with CPU mappings and conversion scratch state for shadow-buffer workflows. Risk is state duplication semantics: comments mark `map`/`data` as transitional and not for export/duplication.
