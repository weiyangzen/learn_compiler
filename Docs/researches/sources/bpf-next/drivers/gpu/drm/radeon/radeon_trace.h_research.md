# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_trace.h

Source group: `group-001792-ab09d1815d36`
Grouped report: `Docs/researches/groups/group-001792-ab09d1815d36_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_trace.h`
Defines the Radeon tracepoint ABI for BO creation, CS submission, VM activity, fences, and semaphores using Linux `TRACE_EVENT`/`DECLARE_EVENT_CLASS`. Important events include `radeon_cs`, `radeon_vm_bo_update`, `radeon_vm_set_page`, `radeon_vm_flush`, `radeon_fence_emit/wait_*`, and `radeon_semaphore_signale`/`wait`.

This header is integration glue between runtime code and ftrace/tracefs, so field layout and event names matter as an external debugging interface. Risks/study points: the semaphore event name is spelled `signale` in the macro and callsites, and `TRACE_INCLUDE_PATH` is fixed to the driver-relative path, which is required for trace generation.
