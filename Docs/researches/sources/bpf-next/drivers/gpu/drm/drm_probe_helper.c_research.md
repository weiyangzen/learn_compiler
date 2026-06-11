# Research: sources/bpf-next/drivers/gpu/drm/drm_probe_helper.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_probe_helper.c`
- Purpose: connector probing/mode enumeration helper library plus HPD/polling infrastructure for KMS drivers.
- Important symbols/config: module param `drm_kms_helper_poll`; validation path `drm_connector_mode_valid()`, `drm_mode_validate_pipeline()`, `__drm_helper_update_and_validate()`; main probe entry `drm_helper_probe_single_connector_modes()`; hotplug/poll APIs `drm_kms_helper_poll_init/enable/disable/fini`, `drm_helper_hpd_irq_event()`, `drm_connector_helper_hpd_irq_event()`.
- Dependencies/integration/risks: depends on connector/encoder/crtc/bridge helper vtables, EDID helpers, sysfs hotplug events, delayed work, and modeset locking with `drm_modeset_acquire_ctx`. Study the lock/retry pattern around `-EDEADLK`, the difference between detect-only and full mode fill, and the fallback/no-EDID DP logic. Risk areas are polling races, connector status churn via `epoch_counter`, and drivers needing correct `polled` flags plus non-destructive `detect(force=false)` behavior.
