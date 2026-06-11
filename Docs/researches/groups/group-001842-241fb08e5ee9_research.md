## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp.c`
- Purpose: core PXP lifecycle/state machine for protected content. It gates support, checks readiness, starts/terminates the default HWDRM session, tracks protected queues/BO keys, and handles suspend/resume plus PXP IRQs.
- Important symbols: `xe_pxp_init()`, `xe_pxp_get_readiness_status()`, `pxp_start()`, `pxp_terminate()`, `pxp_irq_work()`, `xe_pxp_exec_queue_add/remove()`, `xe_pxp_key_assign()`, `xe_pxp_bo_key_check()`. State transitions are driven by `enum xe_pxp_status` and `activation`/`termination` completions.
- Dependencies/integration: depends on forcewake/MMIO (`KCR_*` regs), HuC/GSC readiness, runtime PM, execution queues, and `xe_pxp_submit_*()` for VCS/GSCCS-side commands. `xe_query.c` exposes readiness to userspace.
- Risks: concurrency is the main complexity. Start/terminate paths coordinate mutex, spinlock, completions, IRQ workqueue, and PM refs. BO key validity is explicitly race-prone by design; callers must tolerate invalidation at any time. Platform/FW gating is strict, including Panther Lake GSC build check.
- Study notes: read alongside `xe_pxp_types.h` for states/data layout and `xe_pxp_submit.c` for the actual firmware/hardware submissions.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp.h`
- Purpose: public PXP driver interface.
- Important symbols: support/readiness queries, init/IRQ hooks, PM hooks, exec-queue registration, and BO/GEM key validation helpers.
- Integration role: thin contract consumed by queue management, query ioctl, debugfs, and display/BO validation paths.
- Risks/study notes: interface assumes `struct xe_pxp *` may be `NULL` when disabled; many callers rely on that convention.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_debugfs.c`
- Purpose: debugfs visibility/control for PXP.
- Important symbols: `pxp_info()` prints state/key instance; `pxp_terminate()` simulates a termination interrupt; `xe_pxp_debugfs_register()` installs `pxp/info` and `pxp/terminate`.
- Dependencies/integration: reaches into `xe_pxp` state under `pxp->mutex`, and reuses `xe_pxp_irq_handler()` instead of open-coding termination.
- Risks: `pxp_terminate()` reads `pxp->status` without locking after readiness check; likely acceptable for debugfs but worth noting. Debugfs behavior depends on primary minor/debugfs root existing.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_debugfs.h`
- Purpose: declaration for PXP debugfs registration.
- Integration role: optional debug plumbing only.
- Study notes: no policy here; all behavior is in `xe_pxp_debugfs.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_submit.c`
- Purpose: builds and submits the actual PXP control traffic to VCS and GSCCS/GSC firmware.
- Important symbols: resource allocators (`allocate_vcs_execution_resources()`, `allocate_gsc_client_resources()`), emitters for VCS batch commands, `xe_pxp_submit_session_termination()`, `xe_pxp_submit_session_init()`, `xe_pxp_submit_session_invalidation()`, and `gsccs_send_message()`.
- Dependencies/integration: touches exec queues, BO/VM binding, scheduler jobs, GSC headers/ABI structs, MI/MFX/GSC instruction encodings, and firmware status/error decoding.
- Risks: firmware protocol handling is timing-sensitive. `gsccs_send_message()` retries `PENDING` up to 2s total, assumes BO is mapped at PPGTT address 0, and truncates oversized replies. Failure paths can leave PXP unusable until restart.
- Study notes: this file is the ABI-heavy part of PXP; the command/header structs and status codes are the key material to inspect.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_submit.h`
- Purpose: submission/resource-management API for PXP control traffic.
- Important symbols: alloc/free of execution resources and three session control submit functions.
- Integration role: used by `xe_pxp.c`; keeps firmware/batch logic separated from the state machine.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_types.h`
- Purpose: private PXP state/data definitions.
- Important symbols: `enum xe_pxp_status`, `struct xe_pxp_gsc_client_resources`, and `struct xe_pxp` with VCS resources, GSC resources, IRQ worker state, queue tracking, completions, and key counters.
- Integration role: central schema for all PXP code.
- Risks/study notes: queue list uses a spinlock while status uses a mutex; key counters intentionally do not handle wraparound.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_query.c`
- Purpose: implements the `DRM_XE_DEVICE_QUERY` ioctl family.
- Important symbols: per-query helpers such as `query_engines()`, `query_mem_regions()`, `query_config()`, `query_gt_list()`, `query_hwconfig()`, `query_gt_topology()`, `query_engine_cycles()`, `query_uc_fw_version()`, `query_oa_units()`, `query_pxp_status()`, `query_eu_stall()`, and dispatch table `xe_query_funcs[]`.
- Dependencies/integration: bridges internal driver state to uAPI structs from `xe_drm.h`; uses MMIO/forcewake, TTM managers, OA, topology, firmware version info, and PXP readiness.
- Risks: lots of usercopy/size validation paths; query handlers must exactly match uAPI structure sizes. `query_engine_cycles()` does live MMIO timestamp sampling under forcewake and is unavailable on SR-IOV VFs.
- Study notes: this file is the user-visible capability map. `query_pxp_status()` is the PXP exposure point.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_query.h`
- Purpose: declaration for the query ioctl entrypoint.
- Integration role: consumed by ioctl registration/callers only.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_range_fence.c`
- Purpose: interval-tree tracking of address-range conflicts keyed by dma-fence lifetime.
- Important symbols: interval tree generated by `INTERVAL_TREE_DEFINE`, `xe_range_fence_insert()`, cleanup helpers, tree init/fini, and iterators.
- Dependencies/integration: uses `dma_fence` callbacks, lockless `llist` deferred cleanup, and interval-tree helpers to track outstanding range hazards.
- Risks: caller-owned synchronization is implicit; callback only queues cleanup, and actual removal occurs lazily on insert/fini. `dma_fence_add_callback()` `-ENOENT` handling assumes the fence signaled concurrently.
- Study notes: useful for VM/resource conflict tracking; read header for object ownership model.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_range_fence.h`
- Purpose: range-fence data structures/API.
- Important symbols: `struct xe_range_fence`, `struct xe_range_fence_tree`, `struct xe_range_fence_ops`, iterators, insert/init/fini, and default `xe_range_fence_kfree_ops`.
- Integration role: lightweight reusable primitive for address conflict bookkeeping.
- Study notes: interval endpoints are inclusive `[start, last]`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_reg_sr.c`
- Purpose: register save/restore accumulator and MMIO applier.
- Important symbols: `xe_reg_sr_init()`, `xe_reg_sr_add()`, `xe_reg_sr_apply_mmio()`, `xe_reg_sr_dump()`, `xe_reg_sr_readback_check()`, `xe_reg_sr_lrc_check()`.
- Dependencies/integration: stores merged register programming in an xarray keyed by MMIO address; applies through normal or MCR MMIO reads/writes under forcewake.
- Risks: `compatible_entries()` rejects overlapping bit programming, so table authors must ensure disjoint masks. Non-masked registers may require read-modify-write; masked ones depend on upper-16-bit protocol.
- Study notes: core utility behind workaround and whitelist table processing.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_reg_sr.h`
- Purpose: save/restore public API.
- Integration role: shared by RTP, whitelist, and engine/GT setup paths.
- Study notes: `xe_reg_sr_apply_whitelist()` is declared here but implemented elsewhere.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_reg_sr_types.h`
- Purpose: save/restore type definitions.
- Important symbols: `struct xe_reg_sr_entry` and `struct xe_reg_sr`.
- Integration role: schema for coalesced register programming.
- Risks/study notes: `read_mask` supports selective readback checking; KUnit-only `errors` aids validation.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_reg_whitelist.c`
- Purpose: builds userspace non-privileged register whitelist programming per engine.
- Important symbols: `register_whitelist[]` RTP table, `xe_reg_whitelist_process_engine()`, `whitelist_apply_to_hwe()`, and pretty-printers.
- Dependencies/integration: uses RTP-to-save/restore processing, engine MMIO base offsets, and emits entries into `hwe->reg_sr` via `RING_FORCE_TO_NONPRIV`.
- Risks: finite hardware slot count (`RING_MAX_NONPRIV_SLOTS`); overflow logs and drops later entries. Table correctness is security-sensitive because it controls user MMIO access.
- Study notes: the RTP table captures platform/engine-specific whitelist policy compactly.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_reg_whitelist.h`
- Purpose: whitelist processing/printing declarations.
- Integration role: consumed by engine init and debug/reporting code.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_res_cursor.h`
- Purpose: header-only cursor abstraction for iterating resource layouts across VRAM buddy blocks, scatterlists, or `drm_pagemap_addr` arrays.
- Important symbols: `struct xe_res_cursor`, `xe_res_first*()` initializers, `xe_res_next()`, `xe_res_dma()`, `xe_res_is_vram()`.
- Dependencies/integration: ties TTM resources, Xe VRAM manager buddy blocks, SG lists, and SVM DMA-address arrays into one walk API.
- Risks: heavy reliance on invariants (`start + size <= res->size`, page alignment for DMA arrays, non-null SG/DMA sources). Fallback path treats unknown memory as `XE_PL_TT`.
- Study notes: useful for copy/migration/map code that needs normalized segment walking.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ring_ops.c`
- Purpose: emits ring command prologues/epilogues for scheduled jobs by engine class/platform.
- Important symbols: emit helpers for MI/PIPE_CONTROL/AUX invalidation, `__emit_job_gen12_*()` variants, migration-specific emitter, `has_aux_ccs()`, and `xe_ring_ops_get()`.
- Dependencies/integration: deeply tied to scheduler jobs, LRCs, engine class, GGTT/PPGTT, workarounds, and platform compression model. Writes command streams into ring buffers before dispatch.
- Risks: command ordering is correctness-critical. TLB flush, aux table invalidate, cache flush, and user-fence writes differ by engine class and platform; bugs here can cause hangs or stale mappings. `MAX_JOB_SIZE_DW` bounds every sequence.
- Study notes: this is the main submission preamble logic; compare per-engine differences rather than reading sequentially.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ring_ops.h`
- Purpose: accessor for engine-class-specific ring ops.
- Integration role: scheduling/submission code asks this file which emitter to use.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ring_ops_types.h`
- Purpose: ring-ops type definitions/constants.
- Important symbols: `MAX_JOB_SIZE_DW`, `struct xe_ring_ops` with `emit_job` and optional `emit_aux_table_inv`.
- Study notes: aux invalidation is a pluggable engine-class hook.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_rtp.c`
- Purpose: generic RTP (register table processing) engine that matches rules against device/GT/engine context and applies actions into save/restore tables.
- Important symbols: `rule_matches()`, `xe_rtp_process_to_sr()`, `xe_rtp_process()`, context helpers, and common predicate helpers like `xe_rtp_match_even_instance()`.
- Dependencies/integration: feeds `xe_reg_sr`, powers whitelist/workaround tables, and understands platform/IP/stepping/media/engine-class matching.
- Risks: OR-rule semantics are nontrivial; authors must understand AND groups separated by `XE_RTP_MATCH_OR`. VF processing can be skipped globally with `process_in_vf`.
- Study notes: this is table infrastructure, not policy; actual policies live in files like `xe_reg_whitelist.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_rtp.h`
- Purpose: public RTP DSL: rule/action macros plus processing APIs.
- Important symbols: `XE_RTP_RULES`, `XE_RTP_ACTIONS`, `XE_RTP_ACTION_{WR,SET,CLR,FIELD_SET,WHITELIST}`, `XE_RTP_PROCESS_CTX_INITIALIZER`.
- Integration role: makes register-policy tables compact and mostly declarative.
- Risks/study notes: macros hide substantial structure initialization; understanding expansion is important when debugging table mismatches.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_rtp_helpers.h`
- Purpose: private macro metaprogramming support for RTP tuple expansion and cast-dropping.
- Important symbols: `XE_RTP_PASTE_FOREACH`, `XE_RTP_DROP_CAST`.
- Integration role: purely compile-time glue for `xe_rtp.h`.
- Study notes: no runtime behavior; useful only when deciphering macro expansions.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_rtp_types.h`
- Purpose: RTP core structs/enums.
- Important symbols: `struct xe_rtp_action`, `struct xe_rtp_rule`, `struct xe_rtp_entry_sr`, `struct xe_rtp_entry`, and `struct xe_rtp_process_ctx`.
- Integration role: schema used by the macro DSL and processor.
- Risks/study notes: `u8` fields keep tables compact but imply fixed enum/value ranges.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sa.c`
- Purpose: suballocator manager over a pinned BO, with optional shadow BO support.
- Important symbols: `__xe_sa_bo_manager_init()`, `xe_sa_bo_swap_shadow()`, `xe_sa_bo_sync_shadow()`, `__xe_sa_bo_new()`, `xe_sa_bo_flush_write()`, `xe_sa_bo_sync_read()`.
- Dependencies/integration: wraps DRM suballoc manager over Xe BOs, handles iomem vs normal mappings, and optionally maintains a swap-able shadow buffer.
- Risks: shadow mode requires external locking via `swap_guard`. I/O-memory-backed managers need explicit CPU<->GPU sync copies; normal mappings rely on direct CPU pointer.
- Study notes: this is a reusable allocation primitive for firmware/batch/context backing stores.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sa.h`
- Purpose: public SA manager API and helpers.
- Important symbols: constructors, alloc/init/free, CPU/GPU address helpers, and shadow/swap-guard accessors.
- Integration role: convenience layer over `xe_sa.c`.
- Study notes: default manager init reserves a 4K guard region.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sa_types.h`
- Purpose: SA manager type definition.
- Important symbols: `struct xe_sa_manager` with base suballoc manager, primary/shadow BOs, swap mutex, CPU pointer, and iomem flag.
- Integration role: backing storage schema for SA helpers.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sched_job.c`
- Purpose: lifetime management for scheduled GPU jobs and their fences.
- Important symbols: slab init/exit, `xe_sched_job_create()`, `xe_sched_job_destroy()`, `xe_sched_job_arm()`, `xe_sched_job_push()`, error injection via `xe_sched_job_set_error()`, snapshot helpers, and dependency helper.
- Dependencies/integration: ties together exec queues, DRM scheduler jobs, LRC seqno fences, PM refs, VM/TLB sequencing, user fences, and tracing.
- Risks: fence ownership is subtle. Jobs preallocate per-LRC fences/chain nodes, then arm them later; cleanup must handle partially initialized jobs. TLB flush decisions depend on VM state at arm time.
- Study notes: this file explains how multi-width/parallel jobs are represented and signaled.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sched_job.h`
- Purpose: public scheduler-job API.
- Important symbols: create/destroy/get/put, started/completed checks, arm/push, user-fence init, migration flush flags, snapshots, dependency helper.
- Integration role: consumed by ring submission and scheduler plumbing.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sched_job_types.h`
- Purpose: scheduler-job structs.
- Important symbols: `struct xe_job_ptrs`, `struct xe_sched_job`, `struct xe_sched_job_snapshot`.
- Integration role: shared schema between job creation, ring emitters, and debug/snapshot code.
- Study notes: flexible-array `ptrs[]` carries per-instance batch/head/fence state.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_shrinker.c`
- Purpose: per-device memory shrinker integrating Xe BO shrink/purge policy with Linux reclaim.
- Important symbols: `struct xe_shrinker`, accounting updater `xe_shrinker_mod_pages()`, scan/count callbacks, staged `xe_shrinker_walk()`, runtime-PM helper logic, and `xe_shrinker_create()`.
- Dependencies/integration: walks TTM LRU managers, invokes `xe_bo_shrink()`, consults TTM backup availability, and may wake runtime PM to shrink flat-CCS-backed objects safely.
- Risks: reclaim context is delicate. The code avoids blocking/writeback aggressively, may queue PM wake work instead of synchronously waking, and must not misuse reclaim-unsafe paths.
- Study notes: policy is “purge first, then shrink, then writeback if allowed”.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_shrinker.h`
- Purpose: shrinker API declarations.
- Integration role: BO/accounting code updates page counts; device init creates the shrinker.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sleep.h`
- Purpose: small sleep helpers for relaxed/exponential backoff.
- Important symbols: `xe_sleep_relaxed_ms()` and `xe_sleep_exponential_ms()`.
- Integration role: header-only utility for polling/retry loops.
- Study notes: short delays use `usleep_range(..., +500us)`; long delays fall back to `msleep()`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_soc_remapper.c`
- Purpose: initializes optional SoC remapper callbacks for telemetry/sysctrl MMIO region selection.
- Important symbols: `xe_soc_remapper_init()`, internal setters using `SG_REMAP_INDEX1`.
- Dependencies/integration: depends on feature flags in `xe->info`, root-tile MMIO access, and a spinlock guarding shared remapper register updates.
- Risks: region changes are serialized globally per device; callers rely on function pointers being set only when supported.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_soc_remapper.h`
- Purpose: SoC remapper init declaration.
- Integration role: simple one-function setup API.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov.c`
- Purpose: top-level SR-IOV mode detection and common init.
- Important symbols: `xe_sriov_mode_to_string()`, `xe_sriov_probe_early()`, `xe_sriov_init()`, `xe_sriov_print_info()`, `xe_sriov_init_late()`, plus MMIO-based `test_is_vf()`.
- Dependencies/integration: bridges PCI SR-IOV capability, PF/VF submodules, and per-device workqueue creation.
- Risks: early probe order matters because PF/VF mode affects later initialization. Non-supported hardware with PCI-advertised VFs gets force-clamped to zero VFs to avoid misconfiguration.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov.h`
- Purpose: common SR-IOV API/macros.
- Important symbols: mode helpers, init hooks, and `IS_SRIOV_{PF,VF}` macros.
- Integration role: ubiquitous mode tests used throughout Xe.
- Study notes: `xe_device_sriov_mode()` asserts that mode was probed first.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_packet.c`
- Purpose: serialization/deserialization of VF migration packets for PF-side save/restore streams.
- Important symbols: packet alloc/free/init, single-packet read/write helpers, descriptor/trailer initialization, and descriptor validation.
- Dependencies/integration: works with PF migration state, GT lookup, BO allocation for VRAM packets, and GuC KLV encoding for device descriptor metadata.
- Risks: packet protocol is strict. Header version must match, descriptor KLVs must fit exactly, and write/read APIs are partial and stateful across syscalls. VRAM packets allocate pinned BOs sized to payload.
- Study notes: descriptor currently validates only `devid` and `revid`; trailer is an empty end-of-stream marker.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_packet.h`
- Purpose: packet API declarations.
- Integration role: used by PF migration/control code and packet producers/consumers.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_packet_types.h`
- Purpose: migration packet protocol schema.
- Important symbols: `enum xe_sriov_packet_type`, packed `struct xe_sriov_packet_hdr`, and `struct xe_sriov_packet`.
- Integration role: defines the on-stream header plus in-memory tracking.
- Risks/study notes: header is packed ABI; `type` starts at 1 to expose uninitialized zero values.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf.c`
- Purpose: PF-specific readiness checks and lifecycle initialization.
- Important symbols: `xe_sriov_pf_readiness()`, `xe_sriov_pf_init_early()`, `xe_sriov_pf_init_late()`, `xe_sriov_pf_wait_ready()`, lockdown guard helpers, and `xe_sriov_pf_print_vfs_summary()`.
- Dependencies/integration: consults configfs policy, PCI VF counts, GuC enablement, per-GT PF init, PF migration/service setup, and debug/admin guard infrastructure.
- Risks: PF mode can be downgraded to native mode if prerequisites fail. Guard/lockdown state is important for VF enable sequencing.
- Study notes: this file is the policy gatekeeper for whether PF features come up at all.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf.h`
- Purpose: PF API with `CONFIG_PCI_IOV` stubs.
- Integration role: lets the rest of the driver compile cleanly without SR-IOV support.
- Study notes: late init/wait-ready are only declared in the enabled branch where used.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_control.c`
- Purpose: PF-side VF control orchestration across all GTs.
- Important symbols: pause/resume/stop/reset/FLR sync helpers and migration trigger/finish helpers for save/restore.
- Dependencies/integration: delegates real work to GT-level PF control/migration functions and packet-save initialization.
- Risks: error aggregation is coarse (`result ? -EUCLEAN : err`), so mixed per-GT failures collapse into generic failure. Ordering matters for reset and migration flows.
- Study notes: this is device-level fan-out; GT-level implementations hold the detailed mechanics.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_control.h`
- Purpose: declarations for PF VF-control operations.
- Integration role: consumed by debugfs and higher-level management code.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_debugfs.c`
- Purpose: debugfs control plane for PF/VF SR-IOV administration and migration I/O.
- Important symbols: root/PF/VF population helpers, boolean write adapters to PF/VF control calls, `lockdown_vfs_enabling` open/release semantics, and raw `migration_data`/`migration_size` files.
- Dependencies/integration: glues debugfs to runtime PM, PF control APIs, PF migration read/write, PF service summaries, and per-tile SR-IOV debugfs.
- Risks: many commands are side-effecting writes to debugfs. File-private and inode-private assumptions are central. Migration data files are non-seekable one-shot streams.
- Study notes: path layout is well documented in comments; useful for operator workflow mapping.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_debugfs.h`
- Purpose: PF debugfs registration declaration with config stub.
- Integration role: optional PF-only diagnostics/control surface.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_helpers.h`
- Purpose: PF convenience/assertion helpers.
- Important symbols: `xe_sriov_pf_assert_vfid`, `xe_sriov_pf_get_totalvfs()`, `xe_sriov_pf_num_vfs()`, `xe_sriov_pf_admin_only()`, `xe_sriov_pf_master_mutex()`, and guard helper declarations.
- Integration role: shared utility layer across PF code.
- Study notes: VFID 0 denotes PF in several PF-side APIs.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_migration.c`
- Purpose: PF device-level migration stream manager for VF save/restore.
- Important symbols: per-VF migration state lookup, feature support/disable logic, init/cleanup, blocking save consumer, restore producer, raw read/write streaming, and aggregate migration size query.
- Dependencies/integration: coordinates PF packet protocol with GT-level migration/control endpoints and per-VF waitqueues/mutexes.
- Risks: concurrency and streaming state are delicate. Save side may block waiting for GT data; restore side special-cases descriptor/trailer and validates tile/GT routing. Feature can be disabled globally if prerequisites like memory IRQ are absent.
- Study notes: read with `xe_sriov_packet.c`; together they define the PF-side migration transport.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_migration.h`
- Purpose: PF migration API declarations.
- Integration role: used by PF control, debugfs, and GT migration producers/consumers.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_migration_types.h`
- Purpose: PF migration state structures.
- Important symbols: device-level `struct xe_sriov_pf_migration` and per-VF `struct xe_sriov_migration_state` with waitqueue, mutex, pending packet, trailer, and descriptor.
- Integration role: backing state for the PF migration control/data path.
- Study notes: state is intentionally minimal; most protocol behavior lives in `xe_sriov_pf_migration.c` and `xe_sriov_packet.c`.
