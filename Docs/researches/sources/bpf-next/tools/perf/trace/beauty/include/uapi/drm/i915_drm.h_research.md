# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/drm/i915_drm.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/drm/i915_drm.h`
- Purpose: large Intel i915 DRM userspace ABI header defining ioctl numbers, structs, enums, flags, perf/query interfaces, GEM buffer APIs, context/engine configuration, memory-region extensions, and protected-content/perf/query UAPIs.
- Important symbols/configuration: `struct i915_user_extension` is the extensibility backbone; `enum drm_i915_gem_engine_class`, `struct i915_engine_class_instance`, and `I915_CONTEXT_PARAM_ENGINES` define modern engine addressing; `DRM_I915_*`/`DRM_IOCTL_I915_*` enumerate legacy and current ioctls; GEM objects are modeled through `drm_i915_gem_create[_ext]`, `*_mmap*`, `*_execbuffer2`, `*_context_*`, `*_query*`, `*_perf_*`.
- Dependencies: includes `drm.h` and relies heavily on fixed-width kernel UAPI types, ioctl encoding macros, and `__user` pointers; many structs reference other UAPI-defined types not shown here, so ABI layout stability is critical.
- Integration role: this is the contract between userspace and the i915 kernel driver; perf, tracing, and any decoder/beautifier that wants stable symbolic names for ioctls, query IDs, engine classes, or perf event IDs depends on this header being accurate.
- Risks: the header mixes long-lived legacy ABI with newer extension-chain ABI, so consumers must honor MBZ/reserved fields, ioctl directionality, packed/flexible-array layouts, and subtle compatibility rules such as 32/64-bit pointer handling, deprecated aliases, and context/engine feature gating via `GETPARAM`/`QUERY`.
- Study notes: useful clusters are `GETPARAM` capability discovery, `QUERY` blobs for topology/engines/memory/perf, `EXECBUFFER2` submission plus fences/extensions, context creation/setparam flows, and `GEM_CREATE_EXT` memory-region/protected-content/PAT extensions; comments document many sequencing rules and failure modes directly.
