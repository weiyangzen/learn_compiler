# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_ctx.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_ctx.c`
- Purpose: AIE2 hardware-context lifecycle and job scheduling layer for AMD XDNA. It manages firmware contexts, DRM scheduler jobs, syncobjs, command submission, CU/debug-buffer configuration, suspend/resume, and HMM-driven memory validity handling.
- Important symbols: module param `force_cmdlist`; `struct aie2_ctx_health`; job refcount helpers `aie2_job_release/put`; scheduler callbacks `aie2_sched_job_run/free/timedout`; context lifecycle `aie2_hwctx_init/fini`, `aie2_hwctx_suspend/resume`; command submit path `aie2_cmd_submit()`; resource helpers `aie2_hwctx_col_list()`, `aie2_alloc_resource()`, `aie2_release_resource()`.
- Dependencies/integration: tightly coupled to DRM scheduler (`drm_sched_*`), GEM BOs, syncobjs/fences, XDNA mailbox messaging (`aie2_execbuf`, `aie2_cmdlist_*`, `aie2_sync_bo`, `aie2_config_debug_bo`), PM reference tracking, XRS resource allocator, and HMM/mmu interval invalidation.
- Risks: concurrency is complex: `dev_lock`, `io_lock`, semaphore `job_sem`, syncobj chains, notifier lock, and async fence completion all interact. Timeout recovery destroys/recreates firmware contexts, which is robust but expensive and easy to race. `aie2_populate_range()` retries on invalidated mappings and depends on HMM semantics being exact.
- Study notes: command submission is reservation-aware and adds write fences to every BO. The design uses one firmware mailbox channel per hardware context plus a DRM scheduler entity. `force_cmdlist=true` means even single execbufs usually go through command-list packaging.
