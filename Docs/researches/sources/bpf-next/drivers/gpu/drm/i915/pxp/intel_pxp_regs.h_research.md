# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_regs.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_regs.h`
- Purpose: defines KCR/PXP MMIO register offsets and bits.
- Important symbols: `GEN12_KCR_BASE`, `MTL_KCR_BASE`, `KCR_INIT()`, `KCR_SIP()`, `KCR_GLOBAL_TERMINATE()`, `KCR_INIT_ALLOW_DISPLAY_ME_WRITES`.
- Dependencies/integration: consumed by PXP core/session code to enable PXP, query session-in-play, and request global terminate.
- Risks/study notes: controller base differs between legacy and Meteor Lake/media-tile layouts; `intel_pxp.c` chooses which base to use.
