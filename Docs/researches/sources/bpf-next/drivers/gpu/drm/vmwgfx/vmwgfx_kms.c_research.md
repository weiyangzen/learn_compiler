# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_kms.c

Source group: `group-001827-4933dfd1505d`
Grouped report: `Docs/researches/groups/group-001827-4933dfd1505d_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_kms.c`
- Purpose: core KMS/display-unit glue for vmwgfx. It manages atomic plane/crtc/connector state objects, framebuffer construction around BOs or surfaces, topology validation, present/readback helpers, layout updates, and shared dirty/update helpers.
- Important symbols/configuration: `vmw_kms_funcs` exposes `fb_create`, `atomic_check`, and `atomic_commit`; `vmw_mode_config_helpers` overrides `atomic_commit_tail`; framebuffer creation splits into BO-backed vs surface-backed paths; topology/memory validation uses `dev_priv->max_primary_mem`, `texture_max_*`, `stdu_max_*`, and display-unit type (`legacy`, `screen object`, `screen target`).
- Dependencies: DRM atomic/KMS helpers, vmwgfx BO and surface abstractions, VKMS helper code, present/readback backends (`vmw_kms_sou_*`, `vmw_kms_stdu_*`), execbuf fencing helper (`vmw_kms_helper_validation_finish`), and user-object wrappers that unify BO/surface handling.
- Integration role: this is the central display orchestration layer. IOCTLs and atomic helpers enter here to create framebuffers, validate layouts, dirty/present content, update per-connector placement properties, and suspend/resume state.
- Risks: many paths rely on the “user object” duality (BO vs surface) and switch behavior based on active display backend; implicit-placement/topology rules are easy to violate and return `-EINVAL`; layout update acquires multiple modeset locks with backoff; display memory checks are done in 32-bpp terms even when guest assumptions differ.
- Study notes: useful reading order is `vmw_kms_fb_create()` -> `vmw_kms_new_framebuffer_*()` -> atomic checks (`vmw_kms_atomic_check_modeset`, `vmw_kms_check_topology`) -> dirty/present helpers (`vmw_kms_present`, `vmw_kms_helper_dirty`, `vmw_du_helper_plane_update`). The bottom-of-file `vmw_user_object_*` helpers are important because much of KMS treats BO-backed and surface-backed framebuffers through that abstraction.
