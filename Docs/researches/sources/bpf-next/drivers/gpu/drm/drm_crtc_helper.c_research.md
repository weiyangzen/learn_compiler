# Research: sources/bpf-next/drivers/gpu/drm/drm_crtc_helper.c

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_crtc_helper.c`
- Purpose: legacy CRTC helper library implementing default non-atomic modeset behavior, DPMS orchestration, disable/restore flows, and a minimal atomic-check helper for simple CRTCs.
- Important symbols/configuration: `drm_helper_encoder_in_use()`, `drm_helper_crtc_in_use()`, `drm_helper_disable_unused_functions()`, `drm_crtc_helper_set_mode()`, `drm_crtc_helper_set_config()`, `drm_helper_connector_dpms()`, `drm_helper_resume_force_mode()`, `drm_helper_force_disable_all()`, and `drm_crtc_helper_atomic_check()`.
- Dependencies: driver-provided helper vtables on connectors/encoders/CRTCs (`helper_private`), legacy DPMS semantics, connector iteration APIs, mode duplication/copy helpers, timestamping constants, and full modeset locking.
- Integration role: it is the compatibility layer for old KMS drivers. `drm_crtc_helper_set_config()` acts as the default `set_config` implementation by selecting encoders, wiring connectors to CRTCs, deciding between full modeset vs base update, and invoking prepare/mode_set/commit hooks.
- Risks: the file explicitly warns it is unsuitable for atomic drivers. It performs aggressive state mutation and rollback across connectors, encoders, and CRTCs, with partial restoration on failure. DPMS helpers can invoke disable hooks even when hardware is already off, which is incompatible with atomic invariants.
- Study notes: the most important routine is `drm_crtc_helper_set_config()`, because it documents old ownership semantics: connectors own encoder selection, encoders point at CRTCs, and the helper snapshots/restores these links manually. `drm_crtc_helper_set_mode()` is the core driver callback sequence to study.
