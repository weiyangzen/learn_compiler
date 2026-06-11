# Research: sources/bpf-next/drivers/gpu/drm/drm_client_modeset.c

Source group: `group-001627-98ed060ed774`
Grouped report: `Docs/researches/groups/group-001627-98ed060ed774_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_client_modeset.c`
- Purpose: modeset selection and commit engine for internal DRM clients, including connector probing, mode picking, CRTC assignment, atomic/legacy commit paths, DPMS, and vblank synchronization.
- Important symbols/configuration: `drm_client_modeset_create()/free()` allocate one `drm_mode_set` per CRTC plus connector arrays; `DRM_CLIENT_MAX_CLONED_CONNECTORS` is 8 and cloning is only supported when `num_crtc == 1`; `drm_client_modeset_probe()` is the main selection routine.
- Selection heuristics: helpers choose cmdline, preferred, first, tiled, or fallback non-tiled modes; `drm_client_target_cloned()` tries same-mode cloning, including a 1024x768 DMT fallback; `drm_client_target_preferred()` handles tiled layouts and computes per-connector offsets; `drm_client_firmware_config()` tries to reuse current atomic firmware/BIOS routing before falling back.
- Commit paths: `drm_client_modeset_commit_atomic()` allocates an atomic state, disables non-primary planes, applies rotation if supported, calls `__drm_atomic_helper_set_config()`, optionally forces `crtc_state->active = false`, and either checks or commits with `-EDEADLK` backoff; legacy drivers use `drm_client_modeset_commit_legacy()` and `drm_client_modeset_dpms_legacy()`.
- Dependencies/integration role: depends on connectors, CRTCs, encoders, atomic helpers, legacy modeset helpers, command-line mode parsing, panel orientation metadata, and internal master acquisition (`drm_master_internal_acquire()`).
- Risks/study notes: the CRTC picker is recursive and heuristic-heavy; tiled-display handling has multiple fallback branches; atomic commit resets non-primary planes and zeroes rotation before applying client state; `drm_client_rotation()` computes composite panel-orientation plus cmdline rotation but only accepts hardware support for 0/180-degree rotation in visible code.
