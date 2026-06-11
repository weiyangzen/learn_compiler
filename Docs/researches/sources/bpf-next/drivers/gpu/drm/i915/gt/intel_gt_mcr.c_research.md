# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_mcr.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_mcr.c`
- Purpose: MCR (multicast/replicated register) support: steering-table initialization, lock/semaphore handling, steered read/write helpers, non-terminated target selection, debug reporting, and MCR-aware waiting.
- Important symbols: `intel_gt_mcr_init()`, `intel_gt_mcr_lock/unlock()`, `intel_gt_mcr_read()`, `intel_gt_mcr_read_any()`, `intel_gt_mcr_unicast_write()`, `intel_gt_mcr_multicast_write()`, `intel_gt_mcr_multicast_rmw()`, `intel_gt_mcr_get_nonterminated_steering()`, `intel_gt_mcr_wait_for_reg()`.
- Dependencies/integration: deeply tied to GT topology (`sseu`, l3/mslice masks), uncore forcewake, hardware semaphore registers on MTL+, and register-range tables per platform/steering type.
- Risks/study notes: explicit steering is required to avoid terminated accesses to fused-off/power-gated instances; lock ordering is documented (`mcr_lock` before `uncore->lock`); MTL+ introduces hardware semaphore plus forcewake workaround; this file is central to any safe access of MCR-defined registers.
