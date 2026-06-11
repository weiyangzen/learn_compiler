## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_mmu.c`
Purpose: implements the PowerVR GPU MMU core: cache-flush submission to firmware, DMA-backed page-table memory, raw MMU entry encoding, mirror page-table objects, and map/unmap traversal over scatter-gather memory.

Important symbols/configuration:
- `PVR_DEVICE_PAGE_SIZE` is translated at compile time into Rogue MMU page-size encodings via `ROGUE_MMUCTRL_PAGE_SIZE_X` and related range masks/shifts.
- `enum pvr_mmu_sync_level` plus `PVR_MMU_SYNC_LEVEL_{0,1,2}_FLAGS` track how deep page-table changes propagated.
- `pvr_mmu_flush_exec()` packages `ROGUE_FWIF_KCCB_CMD_MMUCACHE`, waits for completion, and hard-resets via `pvr_power_reset()` on failure.
- `struct pvr_mmu_backing_page` and `{init,fini,sync}` own the actual DMA-visible page-table storage (`alloc_page` + `vmap` + `dma_map_page`).
- Raw entry types `pvr_page_table_l{2,1,0}_entry_raw` document bit layouts and are written with `WRITE_ONCE`.
- Mirror objects `struct pvr_page_table_l{2,1,0}` keep software references, parent links, and `entry_count` refcount-like state.
- `struct pvr_mmu_context` owns the L2 root; `struct pvr_mmu_op_context` carries per-map/unmap traversal state, preallocated tables, free lists, and pending sync state.
- High-level entry points are `pvr_mmu_context_create/destroy()`, `pvr_mmu_op_context_create/destroy()`, `pvr_mmu_map()`, and `pvr_mmu_unmap()`.

Dependencies:
- Firmware/KCCB: `pvr_kccb_send_cmd()`, `pvr_kccb_wait_for_completion()`, `pvr_fw_object_get_fw_addr()`.
- Power/reset path: `pvr_power_reset()`, `pvr_device_lost()`.
- Linux DMA/MM APIs: `dma_map_page`, `dma_sync_single_for_device`, `vmap/vunmap`, `alloc_page`.
- Rogue register definitions from `pvr_rogue_mmu_defs.h`.
- SG DMA mappings via `struct sg_table` / `for_each_sgtable_dma_sg`.

Integration role:
- Supplies the VM-side page-table root DMA address to firmware with `pvr_mmu_get_root_table_dma_addr()`.
- Defers map-related flushes until op-context teardown or later job submission, but unmap teardown forces an MMU flush immediately.
- Uses mirror trees plus raw table writes so higher VM code can map/unmap without scanning raw tables every time.

Risks:
- `pvr_mmu_flush_exec()` always waits in the primary path, even when `wait == false`; the `wait` flag only affects the retry path, which does not match the function contract.
- `pvr_mmu_context_create()` allocates `ctx` and returns `ERR_PTR(err)` on `pvr_page_table_l2_init()` failure without freeing `ctx`.
- Level-0 table getters do not bounds-check variable-size L0 tables; callers must keep indices valid.
- `pvr_mmu_map()` converts any `pvr_mmu_op_context_set_curr_page()` failure into `-EINVAL`, hiding the original error.
- Preallocation counts in `pvr_mmu_op_context_create()` use `sgt_offset + size` directly; this looks conservative and may overallocate on boundary-aligned ranges.

Study notes:
- The code is structured around two representations of the same MMU tree: raw hardware layout and software “mirror” nodes.
- Sync discipline matters: leaf-first `pvr_mmu_op_context_sync_manual()` plus `wmb()` before linking new child tables is the key ordering story.
- `entry_count` drives recursive table removal: deleting the last L0 entry can cascade into L1 and then L2 cleanup.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_mmu.h`
Purpose: public MMU header exposing page-size/address-space constants and opaque context APIs for VM mapping code.

Important symbols/configuration:
- `PVR_DEVICE_PAGE_SIZE`, `PVR_DEVICE_PAGE_SHIFT`, `PVR_DEVICE_PAGE_MASK` are hard-wired to host `PAGE_SIZE/PAGE_SHIFT/PAGE_MASK`.
- Address-space constants are fixed to `SZ_1T` with `PVR_PAGE_TABLE_ADDR_BITS` and `PVR_PAGE_TABLE_ADDR_MASK`.
- Exposed APIs cover MMU cache flush (`pvr_mmu_flush_request_all`, `pvr_mmu_flush_exec`), MMU context lifecycle, op-context lifecycle, and map/unmap entry points.

Dependencies:
- Opaque `struct pvr_device`, `struct pvr_mmu_context`, `struct pvr_mmu_op_context`, `struct sg_table`.
- Consumers are expected to come from VM/context code, not manipulate page tables directly.

Integration role:
- Defines the interface boundary between VM code and MMU implementation.
- Encodes assumptions that must match device features checked elsewhere, especially page size and 1TB VA space.

Risks:
- Page size is not runtime-selectable; any platform with unsupported CPU page size is compile-time rejected.
- The fixed `SZ_1T` VA-space contract means firmware/device feature mismatch is a hard integration point.

Study notes:
- This header is intentionally narrow: callers see contexts and mapping APIs, not page-table internals.
- The constants here directly shape the layout logic in `pvr_mmu.c`.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_power.c`
Purpose: manages GPU/FW power transitions, reset recovery, watchdog monitoring, runtime suspend/resume, and multi-domain power sequencing.

Important symbols/configuration:
- `pvr_device_lost()` marks the device lost and unplugs the DRM device.
- `pvr_power_send_command()` sends FW power KCCB commands and polls `power_sync`.
- `pvr_power_fw_disable()` and `pvr_power_fw_enable()` wrap FW stop/start, IRQ handling, idle/power-off requests, and watchdog work scheduling.
- Watchdog path: `pvr_watchdog_kccb_stalled()` and `pvr_watchdog_worker()` detect stalled KCCB progress and escalate to `pvr_power_reset(..., true)`.
- Two platform power-sequence backends are provided: manual clock/reset ops and `pwrseq`-based ops via `struct pvr_power_sequence_ops`.
- `pvr_power_get_clear()` and `pvr_power_clear_error()` attempt runtime-PM recovery before reset.
- `pvr_power_reset()` is the central recovery routine coordinating queues, FW stop/start, hard reset, IRQs, and lost-device handling.
- `pvr_power_domains_init/fini()` attach ordered PM domains and create inter-domain device links.

Dependencies:
- Firmware control: `pvr_fw_start`, `pvr_fw_stop`, `pvr_wait_for_fw_boot`, `pvr_fw_hard_reset`, `pvr_fw_irq_clear`.
- Queue reset hooks: `pvr_queue_device_pre_reset()`, `pvr_queue_device_post_reset()`.
- Runtime PM, reset controller, clocks, pwrseq consumer API, OF power-domain discovery.
- DRM hot-unplug gating via `drm_dev_enter()/exit()`.

Integration role:
- MMU and queue code depend on this file for recovery: MMU flush failure escalates here, and watchdog/reset behavior assumes queue stop/start hooks work correctly.
- Provides both runtime PM callbacks and out-of-band recovery for FW lockups.

Risks:
- `pvr_power_reset()` does `WARN_ON(pvr_power_get_clear(pvr_dev))` but continues regardless, so reset may proceed after a failed power-reference acquisition.
- In `pvr_watchdog_kccb_stalled()`, `has_active_contexts = list_empty(&pvr_dev->queues.active)` is named opposite to its value; the surrounding health-check logic is hard to trust on inspection.
- Timeout/recovery paths are IRQ- and PM-sensitive; a lost device intentionally leaves IRQs disabled, so callers must tolerate permanent failure afterward.
- `pvr_power_device_resume()` only re-enables FW if `fw_dev.booted` was already true, which makes the boot-state contract important.

Study notes:
- The file separates “device rails/clocks/reset” sequencing from “firmware running” state; reset composes both.
- Watchdog logic treats lack of KCCB forward progress as the main liveness signal.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_power.h`
Purpose: public power-management header exposing watchdog/reset/runtime-PM helpers and platform power-sequence ops.

Important symbols/configuration:
- `pvr_watchdog_init/fini()`, `pvr_device_lost()`, `pvr_power_is_idle()`, suspend/resume/idle callbacks, `pvr_power_reset()`.
- Inline runtime-PM wrappers `pvr_power_get()` and `pvr_power_put()`.
- `struct pvr_power_sequence_ops` defines the platform contract: `init`, `power_on`, `power_off`.
- Externs expose the two implementations: `pvr_power_sequence_ops_manual` and `_pwrseq`.

Dependencies:
- Pulls in `pvr_device.h` and runtime PM headers; consumers are expected to already have `struct pvr_device`.

Integration role:
- Central header for every subsystem that needs safe power references or reset entry points.
- The inline PM wrappers are the lightweight path; `pvr_power_reset()` is the heavy recovery path.

Risks:
- `pvr_power_get()` is a thin `pm_runtime_resume_and_get()` wrapper; callers must handle errors and device-lost cases themselves.
- The sequence-op abstraction is minimal, so platform-specific implementations must also satisfy timing/order requirements not expressed in the type.

Study notes:
- The public surface is intentionally small; most sequencing detail stays in `pvr_power.c`.
- This header is the handoff point between generic driver code and board/platform power integration.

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

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_queue.h`
Purpose: declares the queue, queue-fence, and queue-device public data structures plus the queue subsystem API.

Important symbols/configuration:
- `struct pvr_queue_fence_ctx` holds a fence context ID, seqno, and spinlock.
- `struct pvr_queue_cccb_fence_ctx` extends that with a single waiting `job` plus `job_lock`.
- `struct pvr_queue_fence` wraps `dma_fence` with backpointer to `struct pvr_queue` and async `release_work`.
- `struct pvr_queue` aggregates scheduler state, entity, queue type, active/idle list node, in-flight job count, CCCB fence context, job fence context, timeline UFO, `last_queued_job_scheduled_fence`, CCCB, FW register-state object, FW context offset, and callstack address.
- Public APIs cover job init/arm/push/cleanup, queue create/kill/destroy/process, and device-level init/reset hooks.

Dependencies:
- Requires DRM scheduler types, workqueues, `pvr_cccb`, and `pvr_device`.
- Relies on external definitions for `struct pvr_context`, `struct pvr_job`, and FW object types.

Integration role:
- This header is the shared contract for context code, job code, reset/power code, and FW event processing.
- The `struct pvr_queue` layout shows which state is visible across subsystem boundaries, especially queue lists and timeline UFO plumbing.

Risks:
- Correctness of `cccb_fence_ctx.job` depends on the external serialization guarantee called out in comments.
- Several fields are cross-subsystem coordination points (`node`, `in_flight_job_count`, `last_queued_job_scheduled_fence`); misuse elsewhere would break reset or combined-submit ordering.

Study notes:
- The header exposes enough structure for tight subsystem coupling; it is not a minimal opaque API.
- `last_queued_job_scheduled_fence` is the key state enabling ordering constraints between combined geometry and fragment submissions.
