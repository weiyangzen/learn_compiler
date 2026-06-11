# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_tlb.c

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_tlb.c`
- Purpose: GT-wide full TLB invalidation support, with either direct MMIO invalidation or GuC-mediated invalidation, plus sequencing to suppress redundant flushes.
- Important symbols: `intel_gt_invalidate_tlb_full()`, `intel_gt_init_tlb()`, `intel_gt_fini_tlb()`, internal `wait_for_invalidate()`, `mmio_invalidate_full()`, `tlb_seqno_passed()`.
- Invalidations: pre-XeHP uses plain registers; XeHP+ may use MCR registers aggregated across units. `mmio_invalidate_full()` only targets awake engines and applies a Gen12 OA invalidation WA for certain platforms.
- Sequencing model: `gt->tlb.seqno` is a `seqcount`; callers use a requested seqno and skip work if a later full-invalidate barrier has already passed. `write_seqcount_invalidate()` marks completion under `invalidate_lock`.
- Dependencies: engine PM awake checks, forcewake, MCR access, GT PM wake refs, GuC invalidation hooks, uncore locking, GT wedge/mock checks.
- Integration role: cross-engine MMU coherency barrier used after address-space changes where a full invalidation is required.
- Risks: ordering relies on awake-engine snapshots, MMIO locking against reset, and correct seqno usage by callers. GuC invalidation is conditional on GuC readiness, especially during reset windows.
- Study notes: pair this with the header’s `intel_gt_next_invalidate_tlb_full()` to understand the caller-side protocol.
