## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit.c`
- Purpose: primary GuC submission backend for `xe_exec_queue`; owns queue registration/deregistration, scheduling enable/disable, job submission, timeout/TDR handling, VF pause/unpause flows, multi-LRC and multi-queue group support, and snapshot/debug support.
- Important symbols/configuration: atomic `EXEC_QUEUE_STATE_*` bitfield tracks queue lifecycle; `xe_guc_submit_init/enable/disable/start/stop/pause/unpause/reset_prepare`; `register_exec_queue()` selects normal vs MLRC vs multi-queue registration H2G actions; `submit_exec_queue()` emits `XE_GUC_ACTION_SCHED_CONTEXT*`; `guc_exec_queue_timedout_job()` is the main hang policy; `xe_guc_exec_queue_snapshot_*()` captures per-queue crash state.
- Dependencies/integration: tightly coupled to `xe_guc_ct` transport, `xe_sched`/DRM scheduler, `xe_lrc`, `xe_exec_queue`, GuC ABI headers, `xe_guc_id_mgr`, `xe_vm`, and GT reset/devcoredump paths; installs `guc_exec_queue_ops` into `gt->exec_queue_ops` during init.
- Risks: dense concurrent state machine with atomic bits, wait queues, CT callbacks, and async destroy work; several timeout/recovery branches intentionally trigger GT reset on missed GuC responses; multi-queue CGP sync assumes serialized updates and outstanding-at-most-one request; VF pause/unpause replay logic is subtle and easy to regress.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit.h`
- Purpose: public interface for GuC submission lifecycle, handlers, snapshot utilities, and VF-specific queue registration.
- Important symbols/configuration: exposes enable/disable/start/stop/pause/reset entry points plus G2H handlers such as `xe_guc_sched_done_handler()` and `xe_guc_exec_queue_reset_handler()`.
- Dependencies/integration: consumed by broader Xe GT/uC code; forward-declares `xe_guc`, `xe_exec_queue`, `drm_printer`.
- Study notes: header is a good map of externally visible GuC submission responsibilities; implementation detail remains in `xe_guc_submit.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit_types.h`
- Purpose: shared types/constants for parallel submission scratch layout and exec-queue crash snapshots.
- Important symbols/configuration: workqueue status/type bit masks (`WQ_STATUS_*`, `WQ_TYPE_*`, `WQ_LEN_MASK`, `WQ_GUC_ID_MASK`, `WQ_RING_TAIL_MASK`); `PARALLEL_SCRATCH_SIZE`, `WQ_SIZE`, `WQ_OFFSET`; `struct guc_submit_parallel_scratch`; `struct xe_guc_submit_exec_queue_snapshot`.
- Dependencies/integration: used by submission code to program shared memory layout for MLRC/parallel queues and to format devcoredump/debug output.
- Risks/study notes: scratch layout is ABI-sensitive with GuC firmware; snapshot struct mixes scheduler, queue, LRC, and parallel-workqueue state, so additions must preserve capture/print/free consistency.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_tlb_inval.c`
- Purpose: GuC-backed TLB invalidation backend, including global/GGTT/PPGTT invalidations and optional page reclamation signaling.
- Important symbols/configuration: `send_tlb_inval_*()` families; `normalize_invalidation_range()` computes power-of-two aligned range encoding; `guc_tlb_inval_asid_ops` vs `guc_tlb_inval_ctx_ops` selected by `xe->info.has_ctx_tlb_inval`; `xe_guc_tlb_inval_done_handler()` completes seqno tracking.
- Dependencies/integration: depends on `xe_tlb_inval` core, GuC CT transport, GT stats, VM lookup by ASID, exec-queue activity checks, MMIO fallback registers, and optional PRL suballoc objects.
- Risks: code explicitly assumes GuC processes invalidations in order; ctx-based PPGTT invalidation temporarily moves active exec queues onto a private list under VM read lock plus seqno lock; fallback behavior differs for VF, wedged, force-execlist, and no-range-invalidation platforms.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_tlb_inval.h`
- Purpose: declares GuC TLB invalidation setup and done-handler entry points.
- Important symbols/configuration: `xe_guc_tlb_inval_init_early()` and `xe_guc_tlb_inval_done_handler()`.
- Dependencies/integration: thin bridge between GuC code and generic `xe_tlb_inval`.
- Study notes: no policy here; all behavior lives in `xe_guc_tlb_inval.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_types.h`
- Purpose: core `struct xe_guc` definition plus embedded ID/doorbell manager types.
- Important symbols/configuration: `submission_state` contains GuC ID manager, `exec_queue_lookup` xarray, `stopped/reset_blocked` atomics, lock, enable/init flags, and `fini_wq`; other major submodules include `fw`, `ct`, `ads`, `pc`, `relay`, `engine_activity`, and hwconfig state.
- Dependencies/integration: central aggregation point for nearly all GuC-related subsystems; comments document that ID and doorbell managers rely on `submission_state.lock`.
- Study notes: understanding this struct is necessary before reading submission, CT, relay, and firmware flows; lock ownership and lifetime semantics matter.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_heci_gsc.c`
- Purpose: sets up the GSC/CSC HECI auxiliary device and synthetic IRQ plumbing for MEI-based firmware communication.
- Important symbols/configuration: platform-specific `heci_gsc_def_*` tables choose BAR offset/size and `slow_firmware`; `xe_heci_gsc_init()` picks the definition, allocates irq desc unless polling/survivability boot mode, and registers an auxiliary MEI device; `xe_heci_gsc_irq_handler()` / `xe_heci_csc_irq_handler()` forward GT interrupt bits into `generic_handle_irq_safe()`.
- Dependencies/integration: uses PCI resource 0, Linux auxiliary bus, MEI aux device type, XE platform flags, and survivability mode gating.
- Risks: platform table-driven support means unsupported platforms silently warn and skip; lifecycle depends on `devm_add_action_or_reset`; fake IRQ chip does minimal work and relies on generic irq flow.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_heci_gsc.h`
- Purpose: public definitions for GSC/CSC HECI IRQ bit helpers and device state.
- Important symbols/configuration: `GSC_IRQ_INTF(x)` and `CSC_IRQ_INTF(x)` encode interrupt bits; `struct xe_heci_gsc` holds `mei_aux_device *adev` and synthetic IRQ number.
- Dependencies/integration: used by GT interrupt handling and device init code.
- Study notes: macros document the unusual bit numbering for GSC vs CSC interfaces.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_huc.c`
- Purpose: HuC firmware initialization, optional VRAM relocation, upload, authentication via GuC or GSC, sanitize, and info printing.
- Important symbols/configuration: `xe_huc_init()` enforces media-GT/platform rules and allocates a GSC packet BO when GSC-auth headers exist; `xe_huc_upload()` uploads firmware; `xe_huc_auth()` selects `XE_HUC_AUTH_VIA_GUC` or `XE_HUC_AUTH_VIA_GSC`; `huc_auth_via_gsccs()` builds a PXP 4.3 auth request and submits through GSC.
- Dependencies/integration: relies on generic `xe_uc_fw` state machine, MMIO auth status registers, GSC submission helpers, BO mapping, and SR-IOV/platform feature gating.
- Risks: auth path is platform-sensitive and bifurcated; GSC auth retries on pending responses and treats “already authenticated” specially; initialization deliberately disables HuC on unsupported GTs rather than hard-failing.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_huc.h`
- Purpose: exported HuC API and auth-type enum.
- Important symbols/configuration: `enum xe_huc_auth_types` with GuC vs GSC auth; init/upload/auth/sanitize/print functions.
- Dependencies/integration: used by GT/uC bring-up and debug paths.
- Study notes: small header; implementation complexity is in `xe_huc.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_huc_debugfs.c`
- Purpose: debugfs registration for HuC status output.
- Important symbols/configuration: single `huc_info` file invokes `xe_huc_print_info()` under runtime PM; `xe_huc_debugfs_register()` clones `debugfs_list` into drmm-managed storage and binds `huc` as per-node data.
- Dependencies/integration: depends on DRM debugfs helpers, runtime PM guards, and HuC print routine.
- Risks/study notes: minimal code, but debugfs path assumes runtime PM acquisition succeeds enough to read status.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_huc_debugfs.h`
- Purpose: declaration for HuC debugfs registration.
- Important symbols/configuration: `xe_huc_debugfs_register()`.
- Dependencies/integration: consumed by HuC/GT debugfs setup.
- Study notes: pure declaration header.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_huc_types.h`
- Purpose: defines the persistent HuC object.
- Important symbols/configuration: `struct xe_huc` contains generic firmware state `fw` and optional `gsc_pkt` BO for GSC-based auth packets.
- Dependencies/integration: used by `xe_huc.c` and broader uC container structs.
- Study notes: very small state surface; most behavior is delegated to shared firmware helpers.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine.c`
- Purpose: hardware-engine discovery, fuse filtering, early/init-time setup, register programming, snapshot capture, lookup, and IRQ dispatch.
- Important symbols/configuration: static `engine_infos[]` maps engine IDs to class/instance/IRQ/MMIO base/forcewake domain; `xe_hw_engines_init_early()` prunes engine masks via fuse/config checks and seeds default scheduler properties; `xe_hw_engines_init()` allocates HWSP/execlist or enables ring for GuC mode; `xe_hw_engine_setup_default_lrc_state()` and `hw_engine_setup_default_state()` program RTP-derived defaults; `xe_hw_engine_snapshot_capture()` integrates optional GuC capture.
- Dependencies/integration: central bridge between platform registers, forcewake, GuC/execlist backend choice, GT topology/fuse info, scheduler defaults, IRQ fence delivery, and sysfs grouping.
- Risks: many platform/version-specific branches for fuses and register workarounds; engine availability can be disabled by firmware availability or configfs; default scheduling properties seeded here are later user-tunable, so regressions propagate widely.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine.h`
- Purpose: public API and scheduler-property compile-time bounds for hardware engines.
- Important symbols/configuration: `XE_HW_ENGINE_*_{MIN,MAX}` macros derive from Kconfig or defaults; exports init, IRQ, snapshot, lookup, MMIO access, reservation checks, class-to-string, timestamp read, and forcewake-domain helpers.
- Dependencies/integration: used across exec-queue, sysfs, and GT code.
- Study notes: macros define the legal ranges later enforced by sysfs stores.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_class_sysfs.c`
- Purpose: creates per-engine-class sysfs controls for scheduler properties and companion `.defaults` read-only views.
- Important symbols/configuration: read/write attrs for `job_timeout_ms`, min/max, `timeslice_duration_us`, min/max, and `preempt_timeout_us`, min/max; `xe_hw_engine_timeout_in_range()` validates numeric bounds; `xe_hw_engine_class_sysfs_init()` builds `engines/<class>/` and `.defaults` kobjects.
- Dependencies/integration: operates on `xe_hw_engine_class_intf` shared by all engines in a class, uses runtime PM wrappers, DRM-managed cleanup, and kobject/sysfs primitives.
- Risks: setters use `WRITE_ONCE` only, so readers must tolerate lockless changes; bounds are enforced against current min/max and compile-time absolute min/max, so misordered admin writes can fail; special `ALLOW_ERROR_INJECTION` marks init path testable.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_class_sysfs.h`
- Purpose: declarations and kobject wrapper type for engine-class sysfs.
- Important symbols/configuration: `struct kobj_eclass` ties a `kobject` to `xe_hw_engine_class_intf` and `xe_device`; inline `kobj_to_eclass()` / `kobj_to_xe()`.
- Dependencies/integration: backing type for custom sysfs ops in `xe_hw_engine_class_sysfs.c`.
- Study notes: helper casts are essential because show/store callbacks operate on generic `kobject`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group.c`
- Purpose: groups engines that share fault-sensitive resources and arbitrates between long-running fault mode (`EXEC_MODE_LR`) and DMA-fence mode across attached exec queues.
- Important symbols/configuration: `xe_hw_engine_setup_groups()` creates three groups (RCS/CCS, BCS, VCS/VECS); `xe_hw_engine_group_add_exec_queue()` may suspend LR queues when joining a DMA-fence group; `xe_hw_engine_group_get_mode()` upgrades/downgrades `mode_sem` and switches modes; `xe_hw_engine_group_suspend_faulting_lr_jobs()` and `xe_hw_engine_group_wait_for_dma_fence_jobs()` implement the transition work.
- Dependencies/integration: depends on exec-queue suspend/resume ops, VM execution mode helpers, sync entries, GT stats, and per-group async `resume_wq`.
- Risks: mode transitions combine locking, queue suspension, fence waits, and async resume; `-EAGAIN` path retries after waiting on provided syncs; only fault-mode VMs participate, so mixed workloads require careful reasoning.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group.h`
- Purpose: public API for hardware-engine group setup and execution-mode coordination.
- Important symbols/configuration: add/del exec queue, get/put mode lock pair, mode inference, async resume helper.
- Dependencies/integration: used by exec submission paths that need mutual exclusion between LR and DMA-fence execution styles.
- Study notes: `get_mode()` is annotated as acquiring the group semaphore and must be paired with `put()`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group_types.h`
- Purpose: type definitions for engine-group execution mode and group state.
- Important symbols/configuration: `enum xe_hw_engine_group_execution_mode` and `struct xe_hw_engine_group` with `exec_queue_list`, `resume_work`, `resume_wq`, `mode_sem`, and `cur_mode`.
- Dependencies/integration: owned by `xe_hw_engine` instances via `hw_engine_group` pointer and by group-management code.
- Study notes: comment explains grouping rationale: shared hardware resources can stall peer engines during page faults.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_types.h`
- Purpose: canonical engine-class/engine-ID enums and persistent engine/class/fence snapshot types.
- Important symbols/configuration: `enum xe_engine_class`, `enum xe_hw_engine_id` masks, `XE_HW_ENGINE_MAX_INSTANCE`; `struct xe_hw_engine_class_intf` stores tunable/default scheduler props; `struct xe_hw_engine` carries GT, MMIO, forcewake, IRQ, whitelist/register-save data, class interface, and engine-group pointer; `struct xe_hw_engine_snapshot` is the minimal snapshot payload.
- Dependencies/integration: foundational type header for engine init, sysfs tuning, submission, snapshots, and grouping.
- Risks/study notes: engine ID ordering and bitmask macros are baked into fuse handling and engine masks; snapshot type currently stores only high-level metadata, not raw register dumps.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_error.c`
- Purpose: dGPU hardware-error IRQ handling and RAS accounting for GT, SOC, and CSC/GSC-related fault sources, including boot-time error processing.
- Important symbols/configuration: severity mapping from `enum hardware_error`; PVC-specific register decoding tables for GT/SOC error sources; `csc_hw_error_handler()` schedules survivability-mode enable on Battlemage CSC firmware errors; `gt_hw_error_handler()` and `soc_hw_error_handler()` decode/clear error registers and increment `xe_drm_ras` counters; `xe_hw_error_init()` sets up work and processes latent boot errors.
- Dependencies/integration: tied to platform MMIO error registers, IRQ lock, survivability mode, RAS counters, and optional debug fault injection (`inject_csc_hw_error`).
- Risks: heavily platform-specific, especially PVC and Battlemage branches; handlers clear hardware status as they go, so ordering matters; CSC errors intentionally escalate to survivability mode because the device is considered unrecoverable.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_error.h`
- Purpose: declarations for hardware-error IRQ and init entry points.
- Important symbols/configuration: `xe_hw_error_irq_handler()` and `xe_hw_error_init()`.
- Dependencies/integration: included by tile/device interrupt setup code.
- Study notes: minimal surface; behavior is concentrated in `xe_hw_error.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_fence.c`
- Purpose: dma-fence implementation backed by hardware-written seqnos and signaled via per-engine-class IRQ work.
- Important symbols/configuration: module-level slab cache; `xe_hw_fence_irq_init()/run()/finish()` manage pending fence list and irq_work callback; `xe_hw_fence_ctx_init()` seeds dma-fence context and seqno; `xe_hw_fence_init()` binds fence to seqno map; `xe_hw_fence_signaled()` compares fence seqno against memory; `xe_hw_fence_enable_signaling()` queues the fence on the IRQ pending list.
- Dependencies/integration: uses Linux dma-fence, irq_work, iosys-map reads, per-class `xe_hw_fence_irq`, and GT/device naming for tracing/debug.
- Risks: signaling correctness depends on seqno memory visibility and monotonicity; pending list is protected by the fence lock embedded in dma-fence init; module exit uses `rcu_barrier()` because fence objects free via RCU.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_fence.h`
- Purpose: public API for hardware-fence module lifecycle, IRQ context, allocation, and initialization.
- Important symbols/configuration: `XE_FENCE_INITIAL_SEQNO` deliberately starts near wrap to expose wrap bugs early; exports module init/exit plus context/fence helpers.
- Dependencies/integration: consumed by scheduler/engine code that allocates seqno-backed completion fences.
- Study notes: header is small but the early-wrap seqno choice is a notable testing/debug tactic.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_fence_types.h`
- Purpose: type definitions for hardware-fence IRQ state, context, and fence objects.
- Important symbols/configuration: `struct xe_hw_fence_irq` holds lock, irq_work, pending list, enabled flag; `MAX_FENCE_NAME_LEN`; `struct xe_hw_fence_ctx` stores GT, IRQ, dma-fence context, and next seqno; `struct xe_hw_fence` embeds `dma_fence`, device, name, seqno map, and pending-list link.
- Dependencies/integration: shared by `xe_hw_fence.c` and engine/scheduler code.
- Study notes: one `xe_hw_fence_irq` exists per engine class, so completion scanning is class-scoped rather than per-engine.
