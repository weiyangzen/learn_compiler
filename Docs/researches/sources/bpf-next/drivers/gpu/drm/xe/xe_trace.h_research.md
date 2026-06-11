# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_trace.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_trace.h`
- Purpose: central `TRACE_SYSTEM xe` tracepoint header for core Xe runtime events: TLB invalidation fences, exec queue lifecycle, scheduler jobs/messages, HW fences, MMIO register reads/writes, PM runtime transitions, EU stall reads, and exec-queue saturation.
- Important symbols: reusable `DECLARE_EVENT_CLASS()` blocks (`xe_tlb_inval_fence`, `xe_exec_queue`, `xe_exec_queue_multi_queue`, `xe_sched_job`, `xe_sched_msg`, `xe_hw_fence`, `xe_pm_runtime`), direct `TRACE_EVENT()` definitions (`xe_reg_rw`, `xe_eu_stall_data_read`, `xe_exec_queue_reach_max_job_count`), and device-name helpers like `__dev_name_eq(q)`.
- Dependencies/integration: pulls concrete driver types from exec queue, GuC queue, GT, scheduler job, VM, and TLB invalidation headers; events expose internal state such as `q->guc->id`, `atomic_read(&q->guc->state)`, `job->ptrs[0].batch_addr`, and `fence->dma.context`, so the header is tightly coupled to struct layout.
- Risks/study notes: tracepoints dereference nested pointers aggressively and assume valid object lifetime; they also snapshot live state without extra locking, so traces are observational rather than consistency-guaranteed. `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` are set for out-of-line generation via `<trace/define_trace.h>`.
