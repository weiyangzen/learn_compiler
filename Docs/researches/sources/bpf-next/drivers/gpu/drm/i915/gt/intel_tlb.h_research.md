# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_tlb.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_tlb.h`
- Purpose: TLB invalidation API and small inline seqno helpers.
- Important symbols: `intel_gt_invalidate_tlb_full()`, `intel_gt_init_tlb()`, `intel_gt_fini_tlb()`, `intel_gt_tlb_seqno()`, `intel_gt_next_invalidate_tlb_full()`.
- Dependencies: `seqlock.h`, `intel_gt_types.h`.
- Integration role: minimal public contract for GT TLB barrier coordination.
- Risks/study notes: `intel_gt_next_invalidate_tlb_full()` returns `seqno | 1`, implying callers are expected to request an odd “future barrier” marker before later checking completion against an even-passed seqcount.
