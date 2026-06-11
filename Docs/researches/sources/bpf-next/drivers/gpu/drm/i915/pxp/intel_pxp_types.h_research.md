# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_types.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_types.h`
- Purpose: defines the full `struct intel_pxp` state layout shared across the PXP subsystem.
- Important symbols: backend resource block `gsccs_res`, controller GT pointer, component/link state, `arb_mutex`, `arb_is_valid`, `key_instance`, `stream_cmd`, IRQ/completion/work state, and session event bit definitions.
- Dependencies/integration: ties together core, backends, PM, IRQ, and session code; several fields are explicitly documented with locking or semantic contracts.
- Risks/study notes: `ctrl_gt` is the authoritative tile for KCR/GSC/VDBOX control and may differ from `to_gt(i915)` on media-tile systems. `session_events` are protected by `gt->irq_lock`, while tee messaging uses a separate mutex.
