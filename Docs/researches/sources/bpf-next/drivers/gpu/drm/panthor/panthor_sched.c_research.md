# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_sched.c

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_sched.c`
- Purpose: implements Panthor’s firmware-assisted CSF scheduler, including group/queue objects, job submission, tick-based group rotation, syncwait handling, timeout/reset integration, tiler OOM handling, and per-file resource accounting.
- Important symbols:
  - `struct panthor_scheduler` owns scheduler workqueues, runnable/idle/waiting group lists, CSG slot state, PM tracking, and reset coordination.
  - `struct panthor_group` models a firmware scheduling group: bound VM, queue array, queue masks, fatal/timedout state, suspend buffers, sync objects, and work items.
  - `struct panthor_queue` wraps a DRM scheduler/entity per firmware queue, ring buffer BO, FW interface buffers, syncwait state, timeout state, per-queue fence timeline, and profiling slots.
  - `struct panthor_job` is a submitted indirect CS job with done fence, queue index, ring-buffer placement, and profiling metadata.
  - `tick_work()` is the core host scheduler: syncs current FW state, selects groups by priority/round-robin while respecting AS-slot pressure, suspends/evicts/restarts CSGs, updates runtime PM/devfreq, and reschedules itself.
  - `queue_run_job()` emits a fixed instruction prologue/epilogue around userspace CS, updates queue ring buffer state, schedules/rings doorbells, and attaches completion fences.
  - `sched_process_csg_irq_locked()` / `process_fw_events_work()` convert firmware IRQs into state updates, job completion checks, fault processing, and tick/sync work.
- Dependencies/configuration:
  - Built on DRM GPU scheduler, Panthor firmware interface helpers, MMU VM activation, kernel BO helpers, heap management, runtime PM, and devfreq hooks.
  - Uses fixed `JOB_TIMEOUT_MS`, `MAX_CSG_PRIO`, and firmware-reported limits (`group_num`, `stream_num`, scoreboard slots).
- Integration role:
  - This is the execution heart of the Panthor driver: it turns submitted queue jobs into firmware-visible ring-buffer work and arbitrates limited hardware CSG slots among groups.
  - Depends on MMU code for VM liveness and AS assignment; MMU faults feed back via `panthor_sched_report_mmu_fault()`.
  - Group/queue creation ties together VM ownership, firmware interface memory, private kernel BOs, and DRM scheduling entities.
- Risks:
  - Very concurrency-heavy: scheduler lock, reset lock, queue fence spinlocks, workqueues, IRQ/work split, and runtime PM state all interact.
  - Tick scheduling logic is subtle, especially partial ticks, RT preemption, AS-slot scarcity, and reset races.
  - Job completion depends on firmware-updated sync objects and timeout suspension/resumption behavior; mistakes can produce false timeouts or leaked in-flight jobs.
  - Tiler OOM recovery intentionally allocates memory off the DMA-signaling path via a dedicated workqueue.
- Study notes:
  - Read in this order: group/queue structs, `group_create_queue()`, `panthor_group_create()`, `queue_run_job()`, IRQ processing, then `tick_work()`.
  - The host does not directly execute user command streams; it wraps them in a generated instruction sequence for cache flush, profiling, sync signaling, and error-barrier behavior.
  - `GROUP_REGISTERED` xarray mark distinguishes fully initialized groups from partially constructed entries.
