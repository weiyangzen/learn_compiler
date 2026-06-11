## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo.c`
- Purpose: core Xe buffer-object implementation on top of TTM/DRM GEM. It owns placement selection, migration/eviction, TTM `ttm_tt` lifecycle, mmap/fault handling, pin/unpin, dumb BO creation, GEM ioctls, and purge/decompress flows.
- Important symbols/configuration: `xe_mem_type_to_name`, placement templates (`sys_placement`, `tt_placement`, `purge_placement`), `struct xe_ttm_tt`, `xe_ttm_funcs`, `xe_gem_object_funcs`, `xe_gem_vm_ops`, `xe_gem_create_ioctl()`, `xe_bo_move()`, `xe_bo_move_notify()`, `xe_bo_migrate()`, `xe_bo_validate()`, purge state helpers (`xe_bo_set_purgeable_state()`, `xe_ttm_bo_purge()`), CPU fault path (`xe_bo_cpu_fault*()`), pinned suspend/resume helpers.
- Dependencies: heavy coupling to TTM/DRM (`ttm_bo_validate`, `ttm_pool_alloc`, `drm_gem_*`, `drm_gpuvm_*`, `dma_resv`, `dma-buf`), Xe migration/VM/PM/VRAM subsystems (`xe_migrate*`, `xe_vm_*`, `xe_pm_runtime_*`, `xe_ttm_stolen_*`, `xe_sriov_vf_ccs_*`, `xe_pxp_*`).
- Integration role: this is the central memory-management boundary between userspace GEM APIs, GPU VM bindings, shrinker/reclaim, suspend/resume preservation, imported/exported dma-bufs, and hardware-specific VRAM/system/stolen placements.
- Risks: many paths require the BO `dma_resv` lock and sometimes VM lock; state transitions mix async fences, PM-runtime references, and multi-hop TTM moves; purgeable/pinned/imported BOs have explicit rejection paths for mmap/fault/migration; correctness depends on flag combinations and memory-type distinctions.
- Study notes: track the lifetime in phases: creation/placement setup -> validation/move -> CPU/GPU access -> reclaim/purge -> suspend/resume -> destruction. The most critical logic lives in `xe_bo_move()`, `xe_bo_move_notify()`, `xe_bo_cpu_fault()`, and `xe_gem_create_ioctl()`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo.h`
- Purpose: public BO API and policy header for the Xe driver.
- Important symbols/configuration: BO flags (`XE_BO_FLAG_*`), memory-type aliases (`XE_PL_*`), purgeability enum `xe_madv_purgeable_state`, creation/pin/migrate APIs, helpers like `xe_bo_is_pinned()`, `xe_bo_is_purged()`, `xe_bo_madv_is_dontneed()`, `xe_bo_size()`, `xe_bo_ggtt_addr()`, deferred put helpers.
- Dependencies: exposes contracts against `xe_vm`, `xe_ggtt`, TTM, dma-resv, and SR-IOV/CCS-related state stored in `struct xe_bo`.
- Integration role: defines the driver-wide BO ABI for internal callers; most of `xe_bo.c`, suspend code, VM code, and debug paths build against these declarations and flag encodings.
- Risks: comments explicitly require some flag bits to remain contiguous; many inline helpers require the BO lock; deferred put helpers exist because final freeing can sleep/allocate, so misuse in atomic/reclaim contexts is dangerous.
- Study notes: the flag namespace is the key index into the `.c` logic. Read this header first before tracing placement, pinning, or GEM create behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo_doc.h`
- Purpose: in-tree design documentation for Xe BO behavior.
- Important symbols/configuration: no code, but it defines the intended model for kernel/user/private/external BOs, validation, runtime eviction, suspend/resume handling, and future work.
- Dependencies: conceptually tied to TTM, VM bind/rebind flow, migration engine usage, and pinned-kernel-BO policy.
- Integration role: explains why code in `xe_bo.c` and `xe_bo_evict.c` pins kernel BOs, uses contiguous memory, performs rebinds after moves, and splits early/late restore.
- Risks: documentation may lag implementation; visible code already contains newer concepts like purgeable BOs and config-specific CCS handling that this doc does not cover.
- Study notes: useful for intent and historical rationale, especially around pinned VRAM save/restore and the private vs external BO split.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo_evict.c`
- Purpose: orchestrates bulk BO eviction/restore for suspend, resume, notifier preparation, and device removal.
- Important symbols/configuration: `xe_bo_apply_to_pinned()`, `xe_bo_evict_all_user()`, `xe_bo_evict_all()`, `xe_bo_restore_early()`, `xe_bo_restore_late()`, `xe_bo_pci_dev_remove_all()`, `xe_bo_pinned_init()`.
- Dependencies: pinned-list state in `xe_device`, per-BO helpers from `xe_bo.c`, tile migration wait (`xe_tile_migrate_wait()`), TTM manager-wide eviction APIs, GGTT remap on restore.
- Integration role: this is the policy layer above per-BO migration. It decides ordering: user BOs first, then late external/kernel pinned BOs, then early kernel BOs; restore mirrors that ordering.
- Risks: list movement is lock-sensitive and interacts with PM notifier races; comments note objects may become unpinned while iterating. Device-removal behavior intentionally purges most memory and only preserves/moves specific exported/SVM-style objects.
- Study notes: early vs late pinned lists matter. “Early” kernel BOs must be restorable before GT init; “late” objects may use blitter-assisted restore after GT comes back.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo_evict.h`
- Purpose: exports BO bulk-eviction/restore lifecycle APIs.
- Important symbols/configuration: declarations for all-user eviction, full eviction, prepare/unprepare, early/late restore, PCI removal, and pinned tracking init.
- Dependencies: depends only on `struct xe_device` forward declaration.
- Integration role: consumed by device suspend/remove/probe code to hook BO preservation into the larger device lifecycle.
- Risks: none in this header itself; behavior is entirely defined by the `.c` implementation.
- Study notes: the API shape reveals the lifecycle checkpoints Xe cares about: notifier prepare, suspend eviction, early resume, late resume, and hot-remove cleanup.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo_types.h`
- Purpose: defines the concrete `struct xe_bo` layout and related BO constants.
- Important symbols/configuration: `struct xe_bo` fields for TTM base, placement arrays, GGTT nodes, vmap/kmap, client tracking, user attributes, PXP key, CCS metadata, purgeability state, backup/parent links, and delayed-free node.
- Dependencies: TTM/DRM GPUVA types, `xe_device_types`, `xe_ggtt_types`, SR-IOV constants, `iosys_map`.
- Integration role: this is the shared state container touched across BO, VM, GGTT, client accounting, devmem/SVM, PM suspend, and shrinker paths.
- Risks: many fields have implicit lock/lifetime rules only documented in comments or helper APIs; `madv_purgeable` is lock-protected state, and backup/parent ownership is asymmetric.
- Study notes: map fields back to `xe_bo.c` users. `backup_obj`, `pinned_link`, `vram_userfault_link`, `bb_ccs[]`, and `madv_purgeable` each correspond to a distinct subsystem path.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_configfs.c`
- Purpose: exposes a configfs subsystem `xe/` for pre-bind per-device configuration.
- Important symbols/configuration: `struct xe_config_group_device`, `device_defaults`, configfs attributes for `survivability_mode`, `gt_types_allowed`, `engines_allowed`, `enable_psmi`, context-restore batch buffers, and SR-IOV `max_vfs` / `admin_only_pf`; parsing helpers `lookup_engine_info()`, `parse_engine()`, `parse_wa_bb_lines()`, `wa_bb_store()`.
- Dependencies: Linux configfs/PXI APIs, Xe device descriptors, GT/engine enums, MI command encoding (`MI_LOAD_REGISTER_IMM`), SR-IOV mode helpers, module defaults.
- Integration role: stores device-specific policy before probe. Probe-time code can query whether to enable survivability mode, which GTs/engines to expose, whether PSMI is enabled, and what context-restore test commands to inject.
- Risks: attributes are rejected once the PCI device is already bound; parsing is strict and input-format-sensitive. Context-restore BB configuration can taint behavior and is clearly for testing/debugging, not normal operation.
- Study notes: the file is both interface and parser. The batch-buffer path is especially important: it translates human-readable configfs text into per-engine-class u32 command streams.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_configfs.h`
- Purpose: public interface for configfs-backed device configuration, with compile-time stubs when `CONFIG_CONFIGFS_FS` is disabled.
- Important symbols/configuration: accessors for survivability mode, GT/engine masks, PSMI, context-restore command streams, and PF SR-IOV settings; stub defaults return safe driver defaults.
- Dependencies: `xe_defaults.h`, `xe_hw_engine_types.h`, `xe_module.h`.
- Integration role: lets probe and initialization code read optional pre-bind policy without directly depending on configfs internals.
- Risks: behavior changes silently with Kconfig; callers need to understand that disabled-configfs builds always see baked-in defaults.
- Study notes: the stub section documents the effective fallback policy: all GTs/engines allowed, PSMI off, survivability off, default VF policy.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_debugfs.c`
- Purpose: registers runtime debugfs visibility and tuning knobs for the Xe device.
- Important symbols/configuration: info dump handlers (`info`, `sriov_info`, `workaround_info`), Battlemage residency readers, `forcewake_all`, writable controls for `wedged_mode`, page reclaim HW assist, atomic SVM timeslice, LR/PF min run periods, and late binding disable.
- Dependencies: DRM debugfs helpers, PM runtime guards, MMIO/telemetry, forcewake, GT/tile/debugfs submodules, PXP/PSMI/SR-IOV debugfs, TTM manager debugfs.
- Integration role: operational/debug surface for observing device topology/workarounds and adjusting selected runtime policies or test knobs without changing core code paths.
- Risks: writable debugfs files directly mutate live device policy (`wedged_mode`, time slices, late binding, reclaim assist). Some files are conditionally present only on specific hardware or config modes.
- Study notes: `wedged_mode` is the most semantically important knob because it changes reset policy and the conditions under which the driver wedges the device.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_debugfs.h`
- Purpose: small debugfs registration interface with a no-op stub when `CONFIG_DEBUG_FS` is off.
- Important symbols/configuration: `xe_debugfs_register()`.
- Dependencies: only `struct xe_device`.
- Integration role: keeps debugfs optional at build time while leaving call sites unconditional.
- Risks: none in the header; visibility of runtime debug tooling is purely Kconfig-controlled.
- Study notes: useful as the compile-time boundary for optional diagnostics.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_defaults.h`
- Purpose: centralizes compile-time/default policy constants for the driver.
- Important symbols/configuration: defaults for GuC log level, display probing, VRAM BAR sizing, force-probe string, max VFs, PF admin-only mode, wedged mode/string, and SVM notifier size.
- Dependencies: `xe_device_types.h` for `XE_WEDGED_MODE_*`.
- Integration role: shared default source used by configfs, probe, and general initialization code.
- Risks: defaults are Kconfig-sensitive (`CONFIG_DRM_XE_DEBUG`, `CONFIG_DRM_XE_DISPLAY`, `CONFIG_DRM_XE_FORCE_PROBE`) and therefore build-dependent.
- Study notes: this file explains many “default if not overridden” paths elsewhere, especially configfs and wedge behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_dep_job_types.h`
- Purpose: declares a tiny generic “dependency job” abstraction layered on DRM scheduler jobs.
- Important symbols/configuration: `struct xe_dep_job_ops` with `run_job` / `free_job`, and `struct xe_dep_job` embedding `struct drm_sched_job`.
- Dependencies: DRM GPU scheduler types.
- Integration role: provides a common job shape so one dependency scheduler can execute heterogeneous deferred tasks once their fence dependencies resolve.
- Risks: correctness depends on each concrete job supplying valid ops and managing its own memory/lifetime.
- Study notes: this is intentionally minimal; the interesting behavior lives in the scheduler wrapper.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_dep_scheduler.c`
- Purpose: implements a generic Xe dependency scheduler on top of the DRM scheduler.
- Important symbols/configuration: private `struct xe_dep_scheduler`, backend ops `sched_ops`, constructor `xe_dep_scheduler_create()`, teardown `xe_dep_scheduler_fini()`, accessor `xe_dep_scheduler_entity()`.
- Dependencies: DRM scheduler init/entity APIs, workqueues, `xe_dep_job_types.h`, `xe_device_types.h`.
- Integration role: reusable scheduling primitive for deferred operations that need fence-based dependency ordering but are not tied to a normal GPU exec queue.
- Risks: exported scheduler fences require RCU-safe freeing, hence `kfree_rcu`; failure handling must unwind both scheduler and entity init correctly.
- Study notes: this is a wrapper, not a policy engine. Job semantics come entirely from caller-provided `xe_dep_job_ops`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_dep_scheduler.h`
- Purpose: public API for creating/finalizing/accessing the generic dependency scheduler.
- Important symbols/configuration: `xe_dep_scheduler_create()`, `xe_dep_scheduler_fini()`, `xe_dep_scheduler_entity()`.
- Dependencies: forward declarations for scheduler entity, workqueue, device.
- Integration role: lets other Xe subsystems queue custom dependency jobs without depending on the private scheduler struct layout.
- Risks: none in the header itself.
- Study notes: the exposed entity accessor strongly implies callers submit jobs through standard DRM scheduler entity mechanisms.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_devcoredump.c`
- Purpose: captures and exposes first-failure Xe crash snapshots through Linux `devcoredump`, plus an ASCII85 blob printer utility.
- Important symbols/configuration: `xe_devcoredump()`, `xe_devcoredump_init()`, deferred worker `xe_devcoredump_deferred_snap_work()`, chunked read path `xe_devcoredump_read()`, snapshot formatter `__xe_devcoredump_read()`, timeout `XE_COREDUMP_TIMEOUT_JIFFIES`, chunk limit `XE_DEVCOREDUMP_CHUNK_MAX`, `xe_print_blob_ascii85()`.
- Dependencies: devcoredump core, PM runtime, forcewake, GuC log/CT/capture, exec queue/job/vm snapshot helpers, DRM printer/coredump iterators.
- Integration role: records a structured “snapshot at hang” before recovery/reset mutates device state, then publishes it through sysfs-backed devcoredump nodes.
- Risks: only the first hang is captured until userspace/kernel releases the dump; snapshotting mixes immediate and deferred capture because some paths cannot safely allocate during signaling; large dumps rely on chunk regeneration instead of one giant allocation.
- Study notes: the snapshot lifecycle is: mark captured -> capture minimal crash state synchronously -> queue deferred capture/work -> publish via devcoredump -> free on timeout or userspace release.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_devcoredump.h`
- Purpose: public interface for device-coredump capture and ASCII85 blob printing.
- Important symbols/configuration: `xe_devcoredump()`, `xe_devcoredump_init()`, `xe_print_blob_ascii85()`, plus CONFIG_DEV_COREDUMP stubs.
- Dependencies: forward declarations only.
- Integration role: allows hang/reset code to trigger coredump capture without depending on implementation details.
- Risks: when devcoredump support is disabled, capture becomes a no-op, so callers must not depend on side effects beyond optional diagnostics.
- Study notes: `xe_print_blob_ascii85()` is available regardless of devcoredump Kconfig and is a general dump utility.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_devcoredump_types.h`
- Purpose: defines the in-memory snapshot and live devcoredump container structures.
- Important symbols/configuration: `struct xe_devcoredump_snapshot` stores timestamps, process metadata, GT pointer, deferred work, GuC/exec queue/job/HW engine/VM snapshots, matched capture node, and human-readable read buffer metadata; `struct xe_devcoredump` wraps lock/captured flag/snapshot.
- Dependencies: ktime, mutex, engine-count/type definitions, multiple snapshot type forward references.
- Integration role: shared state between crash-time capture, deferred filling, userspace reads, and final cleanup.
- Risks: snapshot contains many optional pointers that must be individually freed/reset; read-buffer state is mutable across chunked reads and must remain serialized by the lock.
- Study notes: this file is the schema for what a Xe crash dump actually preserves.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_device.c`
- Purpose: top-level Xe DRM device/file lifecycle implementation: file open/close, ioctls, mmap, device creation, multi-stage probe, remove/shutdown, wedge handling, PM-sensitive flush helpers, and ASID-to-VM lookup.
- Important symbols/configuration: `xe_file_open()/close()`, `xe_ioctls[]`, `xe_driver_fops`, `xe_device_create()`, `xe_device_probe_early()`, `xe_device_probe()`, `xe_device_remove()`, `xe_device_shutdown()`, driver-FLR helpers, wedging APIs (`xe_device_declare_wedged()`, `xe_device_validate_wedged_mode()`), cache flush helpers (`xe_device_wmb()`, `xe_device_l2_flush()`, `xe_device_td_flush()`), `xe_device_asid_to_vm()`.
- Dependencies: nearly every major Xe subsystem: BO/TTM, VM, GGTT, GT/tile init, MMIO, IRQ, PM, display, OA, PXP, PSMI, SR-IOV, config defaults, devcoredump, debugfs, sysfs, hwmon, I2C, shrinkers, pagefault, VSEC, late bind, etc.
- Integration role: this is the device orchestration hub. It wires DRM file ops and ioctls to Xe internals, sequences probe in dependency order, registers debug/sysfs/user interfaces, and enforces global failure policy through wedging and shutdown/remove flows.
- Risks: probe is highly ordered and failure-unwind relies on drmm/devm actions; many steps become “must succeed before later HW access” gates. Wedging is a terminal policy state that blocks ioctls and changes recovery expectations. Driver-FLR is deliberately destructive and only used as a final teardown/reset path.
- Study notes: read in layers: userspace entry points (`xe_ioctls`, `xe_mmap`), device creation/probe ordering, then failure policy (`wedged`, FLR, remove/shutdown). The probe sequence shows subsystem dependencies more clearly than any individual header.
