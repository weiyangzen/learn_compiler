# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_bo.c

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bo.c`
- Purpose: thin wrapper layer that forwards display-side GEM/BO questions to the parent driver interface.
- Important symbols/configuration: simple delegators such as `intel_bo_is_tiled()`, `intel_bo_is_userptr()`, `intel_bo_is_shmem()`, `intel_bo_is_protected()`, `intel_bo_key_check()`, `intel_bo_fb_mmap()`, `intel_bo_read_from_page()`, `intel_bo_describe()`, `intel_bo_framebuffer_init()/fini()/lookup()`.
- Dependencies: `display->parent->bo` function table from `drm/intel/display_parent_interface.h`, GEM/DRM framebuffer types, and `to_intel_display(obj->dev)`.
- Integration role: decouples the display code from the concrete memory-object implementation, letting the display side ask generic questions or perform framebuffer-related BO operations through the parent interface.
- Risks: null-checking is inconsistent by design: some hooks are optional and guarded (`is_tiled`, `describe`), while others are assumed mandatory (`is_protected`, `key_check`, framebuffer ops). If parent interface contracts are violated, these wrappers will dereference null function pointers.
- Study notes: this file has no policy; it exists to keep BO ownership outside the display subtree while preserving a display-local call surface.
