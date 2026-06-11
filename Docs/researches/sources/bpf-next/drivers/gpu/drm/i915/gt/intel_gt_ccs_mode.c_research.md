# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_ccs_mode.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_ccs_mode.c`
- Purpose: computes fixed CCS load-balancing mode register contents for DG2.
- Important symbols: `intel_gt_apply_ccs_mode()`, `CCS_MASK(gt)`, `XEHP_CCS_MODE_CSLICE()`, `gt->ccs.cslices`.
- Dependencies/integration: depends on engine availability masks and GT register bitfield macros from `intel_gt_regs.h`.
- Risks/study notes: returns `0` on non-DG2, so callers must know whether programming is meaningful; all enabled cslices are assigned to the first available CCS only, so this is a policy encoder rather than dynamic balancing logic.
