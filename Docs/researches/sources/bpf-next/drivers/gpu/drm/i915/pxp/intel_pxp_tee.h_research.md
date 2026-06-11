# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_tee.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_tee.h`
- Purpose: declarations for TEE transport init/fini and messaging helpers.
- Important symbols: component init/fini, arb-session create command, and `intel_pxp_tee_stream_message()`.
- Dependencies/integration: used by PXP core, session code, and HuC auth helper.
- Risks/study notes: unlike other PXP headers, this one includes `intel_pxp.h` directly, reflecting tighter coupling to the main state object.
