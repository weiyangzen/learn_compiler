# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence.c`
- Purpose: implements a DMA fence that completes when an exec queue has been preempted/suspended.
- Important symbols: `preempt_fence_work_func()`, `preempt_fence_enable_signaling()`, `xe_preempt_fence_alloc/free/arm/create()`, `xe_fence_is_xe_preempt()`.
- Dependencies/integration: uses exec-queue ops (`suspend`, `suspend_wait`, `reset_status`), VM rebind worker queueing, and a global ordered preempt workqueue.
- Risks/study notes: work callback keeps execution inside `dma_fence_begin_signalling()` critical section on purpose because blocking that ordered workqueue can stall unrelated preempt fences. `-EAGAIN` from `suspend_wait()` causes requeue/retry.
