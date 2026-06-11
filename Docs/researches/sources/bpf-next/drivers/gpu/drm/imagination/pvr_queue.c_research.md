# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_queue.c

Source group: `group-001698-a0a011bfa226`
Grouped report: `Docs/researches/groups/group-001698-a0a011bfa226_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_queue.c`
Purpose: implements job-queue scheduling for PowerVR contexts, including dma_fence objects, CCCB/KCCB space management, FW-visible timeline UFO signaling, queue lifecycle, and reset-time scheduler recovery.

Important symbols/configuration:
- Queue-type sizing/helpers: `get_{xfer,frag}_ctx_state_size()`, `get_ctx_state_size()`, `get_ctx_offset()`.
- Fence infrastructure: `pvr_queue_fence_alloc/init/put`, `pvr_queue_cccb_fence_init()`, `pvr_queue_job_fence_init()`, and fence-op tables for job-vs-CCCB timelines.
- Command sizing: `ufo_cmds_size()` and `job_cmds_size()` decide whether a job can fit in the CCCB.
- Internal dependency resolution: `pvr_queue_get_job_cccb_fence()`, `pvr_queue_get_job_kccb_fence()`, and `pvr_queue_get_paired_frag_job_dep()`.
- Scheduler backend hooks: `pvr_queue_prepare_job()`, `pvr_queue_run_job()`, `pvr_queue_timedout_job()`, `pvr_queue_free_job()`.
- FW submission path: `pvr_queue_submit_job_to_cccb()` writes wait UFOs, job command, and update UFO into the CCCB.
- Active/idle tracking: `pvr_queue_update_active_state{,_locked}()`, `pvr_queue_process()`, `pvr_queue_signal_done_fences()`.
- Lifecycle: `pvr_queue_create()`, `pvr_queue_kill()`, `pvr_queue_destroy()`, `pvr_queue_device_init/fini()`, plus reset hooks `pvr_queue_device_pre_reset/post_reset()`.

Dependencies:
- DRM scheduler and dma_fence core.
- PowerVR command-buffer layers: `pvr_cccb`, `pvr_kccb`, FW object allocation/mapping, context/VM helpers.
- Workqueue from `pvr_dev->sched_wq`.
- FW ABI types from `pvr_rogue_fwif_client.h`.

Integration role:
- This is the bridge between userspace jobs and firmware execution: jobs enter through `drm_sched`, become CCCB commands, then completion is tracked via timeline UFO values.
- Queue active/idle lists are shared with power/watchdog/reset code.
- Combined geometry+fragment submission is implemented here by pairing jobs and issuing a combined KCCB kick.

Risks:
- `pvr_queue_create()` checks `type >= sizeof(props)` instead of `ARRAY_SIZE(props)`; small invalid enum values can pass the check and index `props[]` out of bounds.
- `pvr_queue_timedout_job()` has an explicit `FIXME`: it stops/restarts scheduling and reparents fences, but does not actually recover the underlying GPU/FW condition.
- Paired geometry/fragment flow is subtle: PM refs, native dependencies, partial-render fence ordering, and combined kicks all need to stay coherent.
- `pvr_queue_start()` marks contexts faulty if unfinished jobs remain after reset handling; this is a deliberate recovery choice with user-visible fallout.
- CCCB-space gating assumes drm_sched serializes submission so only one job waits on CCCB space at a time.

Study notes:
- There are three distinct fence roles: CCCB-space fence, KCCB-slot fence, and job-done fence.
- `prepare_job()` is not just dependency lookup; it also lazily initializes the completion fence before the job is pending.
- The timeline UFO is the FW-visible completion primitive; `pvr_queue_signal_done_fences()` compares its value to each pending job’s `seqno`.
