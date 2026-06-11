# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ct.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ct.h`
- Purpose: defines the public CT transport state and API used by the rest of GuC support.
- Important symbols: `struct intel_guc_ct_buffer`, `struct intel_guc_ct`, lifecycle functions (`init`, `enable`, `disable`, `fini`), `intel_guc_ct_send()`, and send-flag helpers (`INTEL_GUC_CT_SEND_NB`, `MAKE_SEND_FLAGS`).
- Integration/study notes: the struct exposes synchronization topology directly: per-buffer spinlocks, request tracking lists, receive tasklet, waitqueue, stall timestamp, and optional debug-only lost-and-found/dead-CT state.
