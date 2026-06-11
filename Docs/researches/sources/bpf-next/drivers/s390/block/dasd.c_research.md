# Research: sources/bpf-next/drivers/s390/block/dasd.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/s390/block/dasd.c`
Purpose: Core S/390 DASD block driver runtime, covering device/block allocation, state transitions, request lifecycle, interrupt handling, error recovery orchestration, profiling, queue flushing, online/offline flows, and generic CCW integration.

Important symbols/configuration:
- Global state/waits: `dasd_init_waitq`, `dasd_flush_wq`, `generic_waitq`, `shutdown_waitq`.
- State machine helpers: `dasd_state_*`, `dasd_change_state()`, `dasd_set_target_state()`, `dasd_enable_device()`.
- Core structures managed here: `dasd_device`, `dasd_block`, `dasd_ccw_req`, `dasd_profile`.
- Bottom halves: `dasd_device_tasklet()`, `dasd_block_tasklet()`.
- Request APIs: `dasd_smalloc_request()`, `dasd_fmalloc_request()`, `dasd_add_request_{head,tail}()`, `dasd_start_IO()`, `dasd_term_IO()`, `dasd_cancel_req()`, `dasd_sleep_on*()`.
- Interrupt/ERP paths: `dasd_int_handler()`, `__dasd_process_erp()`, `dasd_generic_uc_handler()`.
- Block MQ integration: `do_dasd_request()`, `dasd_times_out()`, `dasd_mq_ops`, `dasd_device_operations`.
- Generic lifecycle helpers exported to discipline drivers: `dasd_generic_probe()`, `dasd_generic_set_online()`, `dasd_generic_set_offline()`, `dasd_generic_remove()`, path/space-event helpers, shutdown.

Dependencies:
- Deeply coupled to S/390 CCW infrastructure, block MQ, debugfs, async work, timers/tasklets, and many local helpers from `dasd_int.h` plus sibling compilation units.
- Discipline abstraction is central: many operations dispatch through `device->discipline`.

Integration role:
- This is the central engine beneath ECKD/FBA/DIAG DASD disciplines.
- It owns the generic device state machine, request queues, ERP transitions, debug/profiling hooks, and user-visible block device operations.

Risks:
- Concurrency is complex: mixed spinlocks, waitqueues, tasklets, workqueues, timers, and per-request callbacks.
- Safe-offline vs normal-offline paths are subtle and interruptible; races are explicitly handled with flags like `DASD_FLAG_SAFE_OFFLINE_RUNNING`.
- Error handling is multi-layered; request status transitions (`FILLED`, `QUEUED`, `IN_IO`, `NEED_ERP`, `DONE`, etc.) are easy to misuse.
- Profiling/debug paths are interleaved with fast paths and depend on optional config.
- Fast-path request retry logic around path loss, HPF errors, ESE formatting, and autoquiesce has many branch points and depends on discipline callbacks not visible here.

Study notes:
- Read this file in layers: state machine first, then request object lifecycle, then interrupt/device BH, then block BH and blk-mq integration.
- `discipline` is the main extension seam; many “generic” flows are only complete when paired with discipline-specific `check_device`, `build_cp`, `erp_action`, `start_IO`, `term_IO`, and path handlers.
- ESE support and autoquiesce handling are embedded into generic flows rather than isolated, so they affect ordinary request/error reading.
