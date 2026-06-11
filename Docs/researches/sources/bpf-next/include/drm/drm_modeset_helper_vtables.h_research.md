# Research: sources/bpf-next/include/drm/drm_modeset_helper_vtables.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_modeset_helper_vtables.h`
- Purpose: the large helper-vtable contract for CRTC, encoder, connector, plane, and global atomic-helper callbacks.
- Important symbols: `struct drm_crtc_helper_funcs`, `drm_encoder_helper_funcs`, `drm_connector_helper_funcs`, `drm_plane_helper_funcs`, `drm_mode_config_helper_funcs`, plus the inline `*_helper_add()` setters.
- Dependencies/integration: pulls in `drm_crtc.h` and `drm_encoder.h`; almost every KMS helper path described in the comments routes through one of these vtables.
- Integration role: this is the functional spec for helper-based DRM drivers. It documents how legacy hooks, atomic hooks, and helper call ordering interact across the display pipeline.
- Risks/study notes: the comments encode many non-obvious semantic rules: legacy vs atomic meaning of `disable`, `mode_set` incompatibility with universal planes, `atomic_check` purity requirements, commit ordering around `atomic_begin/flush`, and lifetime split between `prepare_fb` and `begin_fb_access`. This header is essential reading before implementing any helper-backed KMS driver.
