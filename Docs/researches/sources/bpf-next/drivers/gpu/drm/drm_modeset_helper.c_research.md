# Research: sources/bpf-next/drivers/gpu/drm/drm_modeset_helper.c

Source group: `group-001634-21f1fe5a6014`
Grouped report: `Docs/researches/groups/group-001634-21f1fe5a6014_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_modeset_helper.c`
Purpose: Small collection of modeset helper utilities that do not fit elsewhere: connector list ordering, framebuffer metadata initialization, legacy CRTC bootstrap, and suspend/resume helpers.

Important symbols/configuration:
- `drm_helper_move_panel_connectors_to_head()` reorders LVDS/eDP/DSI connectors to the front of the connector list.
- `drm_helper_mode_fill_fb_struct()` copies userspace framebuffer metadata into `drm_framebuffer`.
- `drm_crtc_init()` is a legacy helper that allocates a default primary plane using `safe_modeset_formats` and wires it into a CRTC.
- `drm_mode_config_helper_suspend()` / `drm_mode_config_helper_resume()` coordinate polling, client suspend/resume, and atomic suspend state.

Dependencies:
- Atomic helper suspend/resume, client device helpers, probe/poll helpers, framebuffer core, plane helper code.
- Static `primary_plane_funcs` uses `DRM_PLANE_NON_ATOMIC_FUNCS`.
- `safe_modeset_formats` is intentionally minimal: `XRGB8888` and `ARGB8888`.

Integration role:
- Provides compatibility scaffolding for older non-atomic drivers and generic PM/resume behavior for KMS devices.
- Connector ordering helper influences userspace’s “first connected connector” heuristics without changing connector semantics.

Risks:
- `drm_crtc_init()` encodes strong assumptions about primary plane behavior and is explicitly for backward compatibility; atomic/new drivers should not rely on it.
- Suspend helper stores atomic suspend state in `dev->mode_config.suspend_state`; resume requires that pointer to be valid and unique.
- Connector reordering operates under `connector_list_lock`; callers should understand it changes list order only, not registration IDs.

Study notes:
- This is a thin helper file, not a central modeset implementation.
- The suspend/resume helpers are mostly orchestration wrappers around other subsystems, with careful poll disable/enable symmetry.
- `drm_helper_mode_fill_fb_struct()` is a useful reference for what the core expects in framebuffer metadata.
