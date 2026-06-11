# Research: sources/bpf-next/drivers/gpu/drm/drm_mode_config.c

Source group: `group-001634-21f1fe5a6014`
Grouped report: `Docs/researches/groups/group-001634-21f1fe5a6014_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_mode_config.c`
Purpose: Initializes and validates DRM mode-setting core state, creates standard KMS properties, and handles global registration/reset/cleanup of modeset objects.

Important symbols/configuration:
- Registration sequencing: `drm_modeset_register_all()` and `drm_modeset_unregister_all()` cover planes, CRTCs, encoders, connectors.
- Userspace resource query: `drm_mode_getresources()` returns framebuffer/CRTC/encoder/connector IDs and size limits, filtered by leases and writeback visibility.
- Reset path: `drm_mode_config_reset()` invokes reset hooks on colorops, planes, CRTCs, encoders, connectors.
- Property bootstrap: `drm_mode_create_standard_properties()` creates core plane/CRTC properties such as `SRC_*`, `CRTC_*`, `FB_ID`, fences, `MODE_ID`, LUT/CTM blobs, modifier blobs, and size hints.
- Managed init/cleanup: `drmm_mode_config_init()` and `drm_mode_config_cleanup()`.

Dependencies:
- Core DRM object types and registration helpers.
- DRM managed resource API (`drmm_add_action_or_reset`).
- Locking and reservation objects for lockdep warmup (`drm_modeset_*`, `dma_resv`).
- Connector iteration helpers and property constructors.

Integration role:
- Establishes the global `dev->mode_config` state every KMS driver relies on.
- Defines the common property ABI surface exposed to userspace atomic/legacy clients.
- Cleanup tears down lists and object registries in the reverse ownership direction.

Risks:
- Property creation is incremental; failure mid-sequence relies on later `drm_mode_config_cleanup()` to recover.
- `drm_mode_getresources()` notes a FIXME: connectors may be visible before full initialization if driver ordering is wrong.
- Cleanup warns on leaked connectors/framebuffers rather than silently swallowing them, so driver teardown bugs surface here.
- Validation only warns (`WARN`) on inconsistent plane/encoder topology; it does not hard-fail driver init.

Study notes:
- This file is more “global KMS object registry and property ABI” than “modesetting logic.”
- `drmm_mode_config_init()` is the preferred initialization path; it self-registers cleanup.
- Validation logic is especially useful for understanding invariants around `possible_crtcs`, `possible_clones`, primary planes, and cursor-plane exclusivity.
