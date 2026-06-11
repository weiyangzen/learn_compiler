# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_timeline.c

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_timeline.c`
- Purpose: implementation of software timelines backed by HW status page (HWSP) memory, used to track request sequencing, dependencies, and active/idle state per execution timeline.
- Important symbols: `intel_timeline_create*()`, `intel_timeline_pin()/unpin()`, `intel_timeline_enter()/exit()`, `intel_timeline_get_seqno()`, `intel_timeline_read_hwsp()`, `intel_gt_show_timelines()`, internal `hwsp_alloc()`, `intel_timeline_pin_map()`, and RCU teardown path `intel_timeline_fini()`.
- Core model: each timeline owns a fence context and monotonically increasing `seqno`, plus a HWSP location used by requests for breadcrumbs. Some timelines borrow engine status pages; others allocate standalone HWSP pages and set `has_initial_breadcrumb`.
- Lifetime/accounting: `pin_count` tracks GGTT/HWSP pinning, `active_count` tracks whether the timeline is on the GT active list. `i915_active` pins the underlying HWSP VMA while requests are active.
- Sequencing details: `timeline_advance()` increments by `1 + has_initial_breadcrumb`; wraparound on “initial breadcrumb” timelines may relocate the HWSP slot to preserve semaphore requirements and a bit-5 MI_FLUSH_DW workaround.
- Dependencies: VMA/GEM object mapping, active fence tracking, syncmap dependency suppression, DMA fence contexts, GT active timeline list, RCU, runtime debug printing.
- Integration role: central request-ordering primitive used by engine contexts, ring submission, and retire logic.
- Risks: concurrency is subtle across `mutex`, atomic counters, spinlocked GT lists, and RCU. HWSP relocation and reset behavior are correctness-critical for semaphores and suspend/resume.
- Study notes: start with `intel_timeline_init()`, then `intel_timeline_pin()`, then `intel_timeline_enter()/exit()` and `intel_timeline_get_seqno()` to understand steady-state request flow.
