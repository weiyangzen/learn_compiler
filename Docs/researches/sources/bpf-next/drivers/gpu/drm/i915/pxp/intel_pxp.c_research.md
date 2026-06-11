# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp.c`
- Purpose: top-level PXP feature management: detect support mode, initialize controller GT/backend, manage lifecycle, readiness, session restart/teardown, and key/session validation.
- Important symbols: `intel_pxp_init()/fini()`, `intel_pxp_start()/end()`, `intel_pxp_get_readiness_status()`, `intel_pxp_key_check()`, `intel_pxp_invalidate()`, and KCR enable/disable helpers.
- Dependencies/integration: chooses between full PXP session support and tee-link-only support, depending on platform/GSC/MEI/HuC conditions; integrates with runtime PM, GSC-CS or TEE backend, VCS context creation, and context banning on invalidation.
- Risks: readiness semantics intentionally map to UAPI-like return values; callers need to distinguish not-ready vs unavailable. Invalidation races with execbuf are explicitly acknowledged. Backend selection depends on firmware/GSC/HuC availability and platform topology.
- Study notes: `arb_is_valid` is software truth for key validity, not just hardware session-in-play. `key_instance` is used to invalidate protected objects across session renewals.
