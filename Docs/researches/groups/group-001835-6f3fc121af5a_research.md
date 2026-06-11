## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control.c`
- Purpose: PF-side SR-IOV VF lifecycle controller. It implements per-VF async state machines for `pause`, `resume`, `save`, `restore`, `stop`, and `FLR`, plus GuC event handling and worker scheduling.
- Important symbols: `guc_action_vf_control_cmd()` builds PF2GUC control messages; `pf_enter/exit/check_*` manage bitset state; public entry points include `xe_gt_sriov_pf_control_pause_vf()`, `*_resume_vf()`, `*_trigger_save_vf()`, `*_finish_restore_vf()`, `*_trigger_flr()`, `*_wait_flr()`. `pf_process_vf_state_machine()` is the worker dispatcher.
- Dependencies/integration: relies on GuC CT (`xe_guc_ct_send_block`), ABI fields from `guc_actions_sriov_abi.h`, migration helpers (`xe_gt_sriov_pf_migration_*`), config sanitization, PF service reset, monitor cleanup, and shared per-VF metadata in `gt->sriov.pf.vfs[vfid]`. `xe_gt_sriov_pf_control_process_guc2pf()` is the GuC->PF event ingress.
- Risks: state is represented by many independent bits, so correctness depends on disciplined enter/exit ordering; several paths intentionally tolerate out-of-order GuC completion events and mark `MISMATCH`; worker/list logic is lock-protected only around queueing, while state bit operations are lockless atomic bitops; timeout values are hardcoded by state and may be platform-sensitive.
- Study notes: read the DOC diagrams first, then trace one operation end-to-end through `*_enter_wip()`, worker transition functions, GuC done handlers, and final `pf_exit_vf_wip()`. Save/restore are ring-driven producer/consumer flows rather than simple RPCs.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control.h`
- Purpose: exported PF control API for VF lifecycle, migration orchestration, FLR sync/wait, init/restart, and GuC notification processing.
- Important symbols: the header is the contract surface for PF callers; `xe_gt_sriov_pf_control_process_guc2pf()` is compiled out to `-EPROTO` without `CONFIG_PCI_IOV`.
- Dependencies/integration: consumed by PF control/debugfs/migration/service code and likely higher SR-IOV orchestration layers.
- Risks/study notes: note the split between trigger/process/finish calls for save/restore; callers must obey that sequencing and respect paused/stopped prerequisites enforced in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_control_types.h`
- Purpose: defines PF per-VF control state storage and the control worker container.
- Important symbols: `enum xe_gt_sriov_control_bits` enumerates the whole PF-visible VF state machine; `struct xe_gt_sriov_control_state` carries `state` bitmap, `completion done`, and queue `link`; `struct xe_gt_sriov_pf_control` holds the worker and pending list.
- Dependencies/integration: the enum values are used directly as bit indices throughout `xe_gt_sriov_pf_control.c`; `XE_GT_SRIOV_NUM_STATES` sizes the bitmap.
- Risks: bit `0` is intentionally unused because `WIP` starts at `1`; adding new states requires auditing debug string tables, cleanup paths, and worker dispatch ordering.
- Study notes: this file is the best compact map of all internal PF control substates.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_debugfs.c`
- Purpose: builds the PF/VF SR-IOV debugfs tree and exposes provisioning, policy, scheduler-group, runtime, control, and config-blob interfaces.
- Important symbols: `extract_gt()/extract_xe()/extract_vfid()` reconstruct context from dentries; macro-generated setters/getters create numeric debugfs attributes for policy/config/thresholds; `control_write()` maps `"stop"`, `"pause"`, `"resume"` to PF control APIs; `config_blob_*` serializes/deserializes VF config.
- Dependencies/integration: ties together PF config/policy/control/monitor/service modules and debugfs helpers; requires runtime PM guards before mutating HW-backed state; scheduler-group files depend on GuC policy support.
- Risks: many files are writable from debugfs, so validation quality matters; dentry parent walking is layout-dependent; `config_blob_write()` accepts raw user blobs up to 4 KiB and forwards them to restore logic; comments note a TODO where scheduler-group debugfs may be registered before policy init knows real group availability.
- Study notes: the debugfs tree comments are useful for understanding PF/VF hierarchy. The file also shows which PF capabilities are intended for operator control versus read-only inspection.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_debugfs.h`
- Purpose: declares PF debugfs registration/population helpers.
- Important symbols: `xe_gt_sriov_pf_debugfs_register()` and `xe_gt_sriov_pf_debugfs_populate()`.
- Dependencies/integration: under `!CONFIG_PCI_IOV`, only `register()` gets a stub; there is no stub for `populate()`, implying callers are expected to gate usage elsewhere.
- Risks/study notes: asymmetric stubbing is worth remembering when tracing build-time configuration paths.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_helpers.h`
- Purpose: small GT-scoped PF helper layer that forwards to device-level SR-IOV PF helpers.
- Important symbols: `xe_gt_sriov_pf_assert_vfid`, `xe_gt_sriov_pf_get_totalvfs()`, `xe_gt_sriov_pf_master_mutex()`.
- Dependencies/integration: used widely by PF control/policy/monitor code to avoid repeating `gt_to_xe(gt)` conversions.
- Risks/study notes: no logic here, but it signals that VF-ID validation and PF master locking are device-global concepts wrapped at GT granularity.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration.c`
- Purpose: PF-side VF migration data production/consumption. It saves/restores GuC, GGTT, MMIO, and VRAM state and manages a per-VF ptr-ring used by PF worker and userspace.
- Important symbols: `xe_gt_sriov_pf_migration_*_save/restore()` families per data type; `guc_action_vf_save_restore()` issues PF2GUC save/restore opcodes; ring APIs `*_save_produce()`, `*_save_consume()`, `*_restore_produce()`, `*_restore_consume()` bridge worker/userspace; `xe_gt_sriov_pf_migration_size()` estimates total serialized size.
- Dependencies/integration: tightly coupled with PF control save/restore state machines, config serialization (`ggtt`, `lmem`), packet format (`xe_sriov_packet`), GuC CT/buffer helpers, MMIO VF views, BO migration helpers, waitqueues from device-level SR-IOV migration support.
- Risks: migration support is firmware-gated (`>= 70.54`); GuC save/restore returns counts in dwords and malformed counts are mapped to `-EPROTO`; VRAM handling can chunk up to `512M` per packet and relies on fence completion with fixed timeout; ring-full/ring-empty backpressure correctness is central.
- Study notes: the save path is producer-driven by PF control worker; the restore path is producer-driven by userspace. The `data_remaining` bitmap and `vram_offset` are the core per-save progress trackers.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration.h`
- Purpose: public PF migration API and one constant for GuC migration size assumptions.
- Important symbols: `XE_GT_SRIOV_PF_MIGRATION_GUC_DATA_MAX_SIZE` and the save/restore/ring APIs.
- Dependencies/integration: included by PF control and higher PF migration plumbing.
- Risks/study notes: the comment says the GuC size cap is a temporary hardcoded assumption and should eventually come from a query.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration_types.h`
- Purpose: defines per-VF migration state stored in PF metadata.
- Important symbols: `struct xe_gt_sriov_migration_data` with `ptr_ring ring` and `save.{data_remaining,vram_offset}`.
- Dependencies/integration: owned by `struct xe_gt_sriov_metadata`.
- Risks/study notes: only save-side progress is stored here; restore progress is inferred from ring contents and PF control state bits.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor.c`
- Purpose: PF-side adverse-event accounting for VF threshold notifications from GuC.
- Important symbols: `xe_gt_sriov_pf_monitor_process_guc2pf()` parses `GUC_ACTION_GUC2PF_ADVERSE_EVENT`; `xe_gt_sriov_pf_monitor_flr()` clears counters on VF FLR; `xe_gt_sriov_pf_monitor_print_events()` dumps counters per VF.
- Dependencies/integration: uses threshold key/index helpers and PF config to print threshold values; monitor reset is called from PF FLR reset flow.
- Risks: unknown threshold keys are logged and returned as errors; counters are plain increments in per-VF metadata with no locking, assuming serialized event handling.
- Study notes: this is observability only; no throttling or policy action is taken from events here.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor.h`
- Purpose: monitor API surface for FLR cleanup, debugfs printing, and GuC->PF event processing.
- Important symbols: `xe_gt_sriov_pf_monitor_process_guc2pf()` stubbed to `-EPROTO` without `CONFIG_PCI_IOV`.
- Dependencies/integration: called by PF event dispatch and debugfs.
- Risks/study notes: minimal header; behavior is mostly in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor_types.h`
- Purpose: defines per-VF PF monitor storage.
- Important symbols: `struct xe_gt_sriov_monitor` with `guc.events[XE_GUC_KLV_NUM_THRESHOLDS]`.
- Dependencies/integration: embedded in `xe_gt_sriov_metadata`.
- Risks/study notes: simple fixed-size counter array keyed by threshold enum index.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy.c`
- Purpose: PF-side policy provisioning to GuC, including `sched_if_idle`, `reset_engine`, `sample_period`, and scheduler-group configuration.
- Important symbols: `pf_push_policy_*()` build/send KLV policy payloads; public setters/getters are `xe_gt_sriov_pf_policy_set_*`; scheduler-group support is initialized by `pf_init_sched_groups()` and provisioned by `xe_gt_sriov_pf_policy_set_sched_groups_mode()`.
- Dependencies/integration: uses GuC CT indirect buffers, KLV helpers, PF master mutex, engine topology iteration, MLRC queue state, and VF provisioning data (`sched_priority` reset side effect).
- Risks: `xe_gt_sriov_pf_policy_reprovision()` ORs error codes and returns generic `-ENXIO`, losing exact failure provenance; scheduler groups are firmware/platform gated and disallowed with active VFs or active MLRC queues; media-slice grouping is hardcoded and explicitly limited by platform assumptions.
- Study notes: scheduler-group logic is the nontrivial part. `supported_modes` is precomputed from GT topology and exposed through debugfs. Policy “sanitize” resets software state, while “reprovision” pushes state back to GuC.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy.h`
- Purpose: declares PF policy management APIs and scheduler-group capability queries.
- Important symbols: setters/getters, support predicates, init/sanitize/reprovision/print.
- Dependencies/integration: used by PF debugfs and PF reset/reprovision flows.
- Risks/study notes: the header reflects clear separation between capability queries and state mutation.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy_types.h`
- Purpose: defines PF policy data structures and scheduler-group mode enum.
- Important symbols: `enum xe_sriov_sched_group_modes`, `struct xe_gt_sriov_scheduler_groups`, `struct xe_gt_sriov_guc_policies`, `struct xe_gt_sriov_pf_policy`.
- Dependencies/integration: scheduler-group layout uses `struct guc_sched_group` from GuC scheduler ABI.
- Risks: modes array is indexed by enum values, so adding modes requires updating provisioning/init logic; comments note `groups == NULL` means all engines in one group.
- Study notes: useful schema for understanding what debugfs policy files are mutating.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service.c`
- Purpose: PF-side VF service endpoint. It exposes VF/PF ABI handshake and runtime register query over GuC relay, and maintains a cached runtime register snapshot shared with VFs.
- Important symbols: platform/version-specific runtime register tables; `xe_gt_sriov_pf_service_init()/update()` allocate and refresh cached runtime state; `xe_gt_sriov_pf_service_process_request()` dispatches `VF2PF_HANDSHAKE` and `VF2PF_QUERY_RUNTIME`.
- Dependencies/integration: depends on GuC relay ABI, MMIO reads, device/platform version macros, negotiated service version checks in device-level PF service code, and debugfs printing.
- Risks: supported runtime register list is hardcoded per graphics version/platform; malformed request/response lengths are strictly rejected; query pagination assumes response payload sizing in units of packed `reg_data`; unsupported platforms return `-ENOPKG`.
- Study notes: this file is the PF mirror of VF runtime/config discovery. The cached runtime register mechanism exists because some registers are inaccessible to VFs directly.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service.h`
- Purpose: service API for PF init/update, runtime printing, and VF request processing.
- Important symbols: `xe_gt_sriov_pf_service_process_request()` is stubbed under `!CONFIG_PCI_IOV`.
- Dependencies/integration: included by PF service callers and debugfs.
- Risks/study notes: straightforward contract header.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service_types.h`
- Purpose: defines PF service state stored per GT.
- Important symbols: `xe_gt_sriov_pf_service_version`, `xe_gt_sriov_pf_service_runtime_regs`, `xe_gt_sriov_pf_service`.
- Dependencies/integration: per-VF negotiated version is also reused in PF metadata and VF-side state.
- Risks/study notes: runtime data is cached as parallel `regs` and `values` arrays, not a packed transport format.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_types.h`
- Purpose: aggregates all PF-side GT virtualization state and per-VF metadata.
- Important symbols: `struct xe_gt_sriov_metadata` bundles `config`, `monitor`, `control`, negotiated `version`, and `migration`; `struct xe_gt_sriov_pf` owns workers, service, control, policy, spare config, and `vfs`.
- Dependencies/integration: central layout consumed across PF modules; `control_state_index()` in control code relies on array layout to recover VFID from a control-state pointer.
- Risks: array-order assumptions make layout changes nontrivial; per-VF metadata mixes long-lived config with transient state.
- Study notes: this is the top-level schema for PF SR-IOV state on each GT.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_printk.h`
- Purpose: GT-scoped SR-IOV logging macros layering GT and tile context into xe SR-IOV printk helpers.
- Important symbols: `xe_gt_sriov_err/notice/info/dbg`, plus `xe_gt_sriov_dbg_verbose` gated by `CONFIG_DRM_XE_DEBUG_SRIOV`.
- Dependencies/integration: used broadly by PF/VF SR-IOV modules for uniform log prefixes.
- Risks/study notes: in non-debug builds, verbose macro typechecks and compiles out.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf.c`
- Purpose: VF-side SR-IOV control plane. It resets/handshakes with GuC, negotiates PF relay ABI, queries config/runtime state, virtualizes inaccessible register reads, and handles post-migration recovery.
- Important symbols: `xe_gt_sriov_vf_bootstrap()`, `xe_gt_sriov_vf_query_config()`, `xe_gt_sriov_vf_connect()`, `xe_gt_sriov_vf_query_runtime()`, `xe_gt_sriov_vf_read32()`, `xe_gt_sriov_vf_migrated_event_handler()`, migration worker `vf_post_migration_recovery()`.
- Dependencies/integration: uses GuC MMIO request/reply ABI, GuC relay to PF, tile-level GGTT/LMEM storage, GGTT node shifting, default LRC/HWSP rebasing, CCS rebasing, GuC CT/submit restart logic, memirq for early migrated-event detection.
- Risks: version negotiation is strict about major compatibility and disallows GuC interface changes after first bootstrap; config re-query after migration treats resource reassignment as `-EREMCHG`; migration recovery is multi-stage and wedges the device on failure; several guarantees rely on memirq visibility semantics called out explicitly in comments.
- Study notes: there are two separate handshakes: VF<->GuC ABI and VF<->PF relay ABI. Post-migration recovery is the most complex path: shutdown, `RESFIX_START`, local fixups, `RESFIX_DONE`, rearm/kickstart, with media/primary GT ordering on shared workqueue platforms.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf.h`
- Purpose: public VF-side SR-IOV API for bootstrap, config/runtime queries, migration handling, virtual register access, printing, and migration wait helpers.
- Important symbols: exported helpers mirror the major flows in `xe_gt_sriov_vf.c`.
- Dependencies/integration: consumed by VF initialization, debugfs, and register access paths.
- Risks/study notes: function set clearly separates bootstrap/connect/query/migration phases.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_debugfs.c`
- Purpose: registers VF-specific GT debugfs entries under `gtX/vf`.
- Important symbols: `vf_info[]` exposes `self_config`, `abi_versions`, and optionally `runtime_regs`; in debug builds `resfix_stoppers` provides migration delay injection control.
- Dependencies/integration: reuses simple GT debugfs show wrapper with VF print functions from `xe_gt_sriov_vf.c`.
- Risks: `resfix_stoppers` is explicitly a testing hook that can stall migration recovery.
- Study notes: useful for observing negotiated ABI/runtime state without tracing MMIO or relay traffic.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_debugfs.h`
- Purpose: declares VF debugfs registration entry point.
- Important symbols: `xe_gt_sriov_vf_debugfs_register()`.
- Dependencies/integration: used by GT debugfs setup for VF devices.
- Risks/study notes: no build-time stubbing here; caller selection must already be VF-specific.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_types.h`
- Purpose: defines VF-side GT virtualization state layout.
- Important symbols: `xe_gt_sriov_vf_selfconfig`, `xe_gt_sriov_vf_runtime`, `xe_gt_sriov_vf_migration`, and top-level `xe_gt_sriov_vf`.
- Dependencies/integration: runtime register cache is a dynamic array of `{offset,value}` pairs used by `bsearch`; migration struct stores worker state, waitqueue, scratch buffer, debug knobs, and visibility flags.
- Risks: several booleans in migration state are concurrency-sensitive and paired with `READ_ONCE/WRITE_ONCE`; `resfix_marker` is only `u8`, so wraparound is expected and zero is avoided explicitly.
- Study notes: this file is the data-model companion to the long migration recovery logic in `xe_gt_sriov_vf.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats.c`
- Purpose: GT statistics collection/printing/clearing using per-CPU counters.
- Important symbols: `xe_gt_stats_init()`, `xe_gt_stats_incr()`, `xe_gt_stats_print_info()`, `xe_gt_stats_clear()`, and the `stat_description[]` table mapping enum IDs to user-visible names.
- Dependencies/integration: uses `alloc_percpu`, `this_cpu_add`, and drm-managed cleanup; printed through `drm_printer`.
- Risks: `xe_gt_stats_clear()` is explicitly racy if stats are updated concurrently; invalid stat IDs are silently ignored in `xe_gt_stats_incr()`.
- Study notes: this is performance-oriented observability plumbing, not SR-IOV-specific despite living in GT code near it.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats.h`
- Purpose: debugfs-gated GT stats API plus inline timing helpers.
- Important symbols: API functions compile to stubs when `CONFIG_DEBUG_FS` is off; `xe_gt_stats_ktime_us_delta()` and `xe_gt_stats_ktime_get()` compile out when stats are disabled.
- Dependencies/integration: used by callers wanting near-zero overhead when debugfs/stats are not enabled.
- Risks/study notes: only `init` and `incr` stubs are provided in the disabled branch here; print/clear are absent because callers are presumably debugfs-gated elsewhere.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats_types.h`
- Purpose: defines GT stats counter IDs and per-CPU storage layout.
- Important symbols: large `enum xe_gt_stats_id` covering SVM faults/migration, LR queue events, and PRL counters; `struct xe_gt_stats` is cacheline-aligned.
- Dependencies/integration: enum indices match `stat_description[]` in the `.c`.
- Risks: adding/removing enum entries requires keeping description table synchronized.
- Study notes: the enum names reveal intended telemetry categories even without reading producer sites.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sysfs.c`
- Purpose: creates a per-GT sysfs kobject under the parent tile sysfs node and registers managed teardown.
- Important symbols: custom `kobj_type`, `struct kobj_gt` allocation/init, `xe_gt_sysfs_init()`.
- Dependencies/integration: ties GT objects into sysfs hierarchy for later feature groups like throttle.
- Risks: lifetime relies on `devm_add_action_or_reset` plus `kobject_put`; failure path correctly drops partially added kobject.
- Study notes: minimal infrastructure file; its main value is enabling GT-specific sysfs group attachment.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sysfs.h`
- Purpose: sysfs init declaration and helper to recover `xe_gt` from a GT kobject.
- Important symbols: `kobj_to_gt()`.
- Dependencies/integration: used by GT sysfs consumers such as throttle code.
- Risks/study notes: thin wrapper around `container_of`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sysfs_types.h`
- Purpose: defines the GT-specific wrapper object stored in sysfs.
- Important symbols: `struct kobj_gt { struct kobject base; struct xe_gt *gt; }`.
- Dependencies/integration: used by `kobj_to_gt()` and `xe_gt_sysfs_init()`.
- Risks/study notes: simple glue type.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_throttle.c`
- Purpose: exposes GT throttling state and reasons through sysfs under `freq*/throttle/`.
- Important symbols: `xe_gt_throttle_get_limit_reasons()` reads platform-specific MMIO reason registers/masks; `reason_show()` and `reasons_show()` expose per-reason and aggregated status; platform-specific attribute groups differ for Crescent Island.
- Dependencies/integration: depends on GT sysfs hierarchy, runtime PM, MMIO register definitions, and platform ID/version checks.
- Risks: attribute enumeration in `reasons_show()` assumes all meaningful masks are represented in the chosen group; unknown reason bits trigger a one-time DRM warning; status uses `U32_MAX` mask as a special case.
- Study notes: this is a good example of sysfs attribute-group selection by platform. The aggregated `reasons` file is designed to avoid races relative to reading `status` plus per-reason files separately.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_throttle.h`
- Purpose: declares GT throttle sysfs init and raw reason-bit query helper.
- Important symbols: `xe_gt_throttle_init()`, `xe_gt_throttle_get_limit_reasons()`.
- Dependencies/integration: used by GT init/sysfs setup and any internal status consumer.
- Risks/study notes: minimal API; details are entirely in the `.c`.
