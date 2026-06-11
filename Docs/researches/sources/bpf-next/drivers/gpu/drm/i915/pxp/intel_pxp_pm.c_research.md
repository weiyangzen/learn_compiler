# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_pm.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_pm.c`
- Purpose: integrates PXP with system suspend, runtime suspend, and resume flows.
- Important symbols: `intel_pxp_suspend_prepare()`, `intel_pxp_suspend()`, `intel_pxp_resume_complete()`, `intel_pxp_runtime_suspend()`, `intel_pxp_runtime_resume()`, and `_pxp_resume()`.
- Dependencies/integration: coordinates `intel_pxp_end()`, invalidation, runtime PM wakerefs, and backend/component presence.
- Risks/study notes: non-GSC backend resumes only if component is bound again; GSC backend can reinit without component rebinding. Runtime suspend forcibly invalidates `arb_is_valid` and tears down HW state.
