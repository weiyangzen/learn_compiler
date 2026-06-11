# Research: sources/bpf-next/drivers/gpu/drm/drm_encoder.c

Source group: `group-001630-66ad2e432f96`
Grouped report: `Docs/researches/groups/group-001630-66ad2e432f96_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_encoder.c`
- Purpose: DRM encoder object lifecycle and registration code, plus the userspace `GETENCODER` ioctl implementation.
- Important symbols/configuration: `drm_encoder_register_all()` / `drm_encoder_unregister_all()` manage debugfs and late/early driver hooks; `__drm_encoder_init()` is the common constructor; `drm_encoder_init()` is the unmanaged API and requires `funcs->destroy`; `drmm_encoder_init()` and `__drmm_encoder_alloc()` are managed-resource variants and forbid a destroy hook; `drm_encoder_cleanup()` tears down bridges, mode object state, name storage, and list membership.
- Dependencies: DRM mode objects, bridge chaining, managed resource helpers (`drmm_*`), connector iteration, modeset locking, and leasing/filtering for userspace visibility.
- Integration role: encoders sit between CRTCs and connectors, but this file mainly provides framework plumbing rather than link-specific behavior. Driver encoder implementations subclass `struct drm_encoder` and rely on these helpers for registration and cleanup.
- Runtime behavior: `drm_encoder_get_crtc()` prefers atomic connector state to infer the active CRTC and falls back to legacy `encoder->crtc` only when the device is not using atomic state. `drm_mode_getencoder()` exposes encoder type, current leased CRTC, possible CRTCs, and clone mask to userspace.
- Risks: encoder indices are capped at 32 because clone/possible masks are 32-bit; cleanup assumes encoder-list ordering is effectively static; atomic vs legacy CRTC lookup semantics intentionally avoid stale pending state but can return `NULL` more often on atomic drivers.
- Study notes: the main architectural distinction is unmanaged vs `drmm_` managed lifetime. If reviewing driver code, check which init path it uses and whether bridge cleanup and destroy ownership match that choice.
