# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd.h`
- Purpose: declaration for session termination command submission.
- Important symbols: `intel_pxp_terminate_session(struct intel_pxp *pxp, u32 idx)`.
- Dependencies/integration: consumed by session teardown logic.
- Risks/study notes: no other command helpers are exported; command-stream construction remains private to the `.c` file.
