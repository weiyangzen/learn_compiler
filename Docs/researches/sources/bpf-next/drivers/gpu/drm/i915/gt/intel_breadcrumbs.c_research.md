# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs.c

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs.c`
- Purpose: manages request completion signaling via engine interrupts, deferred `irq_work`, per-context waiter lists, and DMA-fence completion callbacks.
- Important symbols: `intel_breadcrumbs_create()`, `i915_request_enable_breadcrumb()`, `i915_request_cancel_breadcrumb()`, `signal_irq_work()`, `insert_breadcrumb()`, `intel_context_remove_breadcrumbs()`, `intel_engine_print_breadcrumbs()`.
- Dependencies: engine IRQ enable/disable hooks, GT PM wakerefs, RCU-protected context/request lists, DMA-fence internals, request state helpers, and timeline retirement hooks.
- Integration role: this is the bridge between GPU completion interrupts and fence signaling seen by request waiters; it also controls when per-engine breadcrumb IRQs stay armed.
- Risks: concurrency-heavy code with mixed spinlocks, RCU, `irq_work`, and atomic flags; ordering of per-context `signals` list is correctness-critical; lazy IRQ arm/disarm logic optimizes latency/power but complicates reasoning.
- Study notes: read `signal_irq_work()` carefully; it explains the design tradeoff between interrupt cost and waiter wakeup latency.
