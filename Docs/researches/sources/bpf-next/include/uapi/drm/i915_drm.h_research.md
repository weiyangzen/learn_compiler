# Research: sources/bpf-next/include/uapi/drm/i915_drm.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/i915_drm.h`
- Purpose: massive Intel i915 userspace ABI header covering legacy DRI paths, GEM buffer management, execbuffer submission, context/VM management, perf/OA, engine discovery, memory-region queries, and newer extension-based object/context creation.
- Important symbols/configuration: `struct i915_user_extension` is the core forward-compat pattern; engine taxonomy is `enum drm_i915_gem_engine_class` plus `struct i915_engine_class_instance`; execution centers on `drm_i915_gem_execbuffer2`, `drm_i915_gem_exec_object2`, and many `I915_EXEC_*` / `EXEC_OBJECT_*` flags; capability discovery is split between `GETPARAM` (`I915_PARAM_*`) and `QUERY` (`DRM_I915_QUERY_*`).
- Important symbols/configuration: modern allocation/configuration paths are `drm_i915_gem_create_ext` with extensions for memory regions, protected content, and PAT; context setup uses `drm_i915_gem_context_create_ext`, `drm_i915_gem_context_param`, engine maps, load-balance/bond/parallel-submit extensions; VM separation uses `drm_i915_gem_vm_control`.
- Dependencies: includes `drm.h` and relies heavily on DRM integer types, ioctl builder macros, syncobj/sync_file conventions, clip rect types, and GEM handle semantics. Many structs embed user pointers as `__u64` for compat.
- Integration role: this is the contract user drivers and tooling use to discover hardware topology, create BOs, choose placement/caching, submit work to specific engines or engine maps, synchronize via fences/syncobjs, inspect perf streams, and manage protected/PXP or local-memory behaviors.
- Risks: ABI is extremely compatibility-sensitive; many fields are MBZ/reserved and must stay zero; old and new interfaces coexist (`GEM_EXECBUFFER` removed, legacy tiling/caching/set-domain semantics still documented); many flags have coupled rules (`FENCE_OUT` requires WR ioctl, extension chains require zeroed reserved fields, some caching/set-domain APIs are rejected on newer discrete platforms).
- Study notes: read in layers: `GETPARAM`/`QUERY` discovery first, then BO creation/mmap, then submission (`exec_object2`/`execbuffer2`), then context engine maps/extensions, then perf/query/memory-region extensions. The file also documents migration away from ad hoc ioctls toward extension chains and query blobs.
