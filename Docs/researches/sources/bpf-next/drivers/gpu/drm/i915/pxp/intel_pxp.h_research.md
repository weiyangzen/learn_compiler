# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp.h`
- Purpose: public PXP API surface for init/lifecycle, readiness, termination, key validation, and invalidation.
- Important symbols: `intel_pxp_is_supported/enabled/active`, `intel_pxp_start/end`, `intel_pxp_get_readiness_status`, `intel_pxp_key_check`, `intel_pxp_invalidate`.
- Dependencies/integration: thin declaration layer consumed by PM, session, backend, and object/context code.
- Risks/study notes: interface exposes logical state (`enabled`, `active`) separately; many call sites need the stronger `enabled` or `active` check, not just “supported.”
