# Research: sources/bpf-next/include/drm/drm_framebuffer.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_framebuffer.h`
Defines framebuffer callbacks (`drm_framebuffer_funcs`), the core `drm_framebuffer` object, reference helpers, list iteration, and the specialized `drm_afbc_framebuffer`. Key fields are format/pitches/offsets/modifier/size, per-plane GEM backing objects, file ownership list hooks, and internal flags such as `DRM_FRAMEBUFFER_HAS_HANDLE_REF`. It depends on format metadata, mode objects, GEM, and scheduler/task naming. Integration role is the scanout object shared between user-created FBs, plane state, and GEM helpers. Risks are modifier/offset interpretation, object lifetime via mode-object refcounting, and the distinction between logical framebuffer geometry and backing-storage layout.
