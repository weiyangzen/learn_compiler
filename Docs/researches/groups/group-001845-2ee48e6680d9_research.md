## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm.c`
Purpose: central Xe GPU virtual memory implementation. It owns VM lifetime, VMA creation/destruction, bind/unbind/prefetch ioctls, rebind after eviction/userptr invalidation, fault-mode helpers, compute-mode preempt fencing, PAT/PTE encoding, snapshots, and fault reporting.

Important symbols/configuration: `xe_vm_create()`, `xe_vm_close_and_put()`, `xe_vm_bind_ioctl()`, `xe_vm_rebind()`, `preempt_rebind_work_func()`, `ops_execute()`, `xe_vm_invalidate_vma()`, `xe_vm_snapshot_*()`. Mode flags (`XE_VM_FLAG_*`) drive very different paths: long-running/preempt-fence mode, fault mode, scratch-page mode, migration VM, no-overcommit. PAT/PTE helpers (`xelp_*encode*`) define hardware page-table encoding.

Dependencies: heavily layered on DRM GPUVM/GPUSVM (`drm_gpuvm_*`, `drm_exec`, `drm_gpuva_*`), dma-resv/fences, Xe BO/PT/migrate/SVM/sync/TLB invalidation/exec queue subsystems, and platform workarounds (`XE_GT_WA`). It also depends on generated OOB workaround tables and UAPI structs from `xe_drm.h`.

Integration role: this is the VM control-plane glue between userspace ioctls and low-level page-table update jobs. It converts high-level GPUVA ops into `xe_vma_ops`, prepares/locks BOs and VM reservations, submits PT updates per tile, records fences, and coordinates with page-fault and preempt/rebind flows so VM changes stay ordered against execution.

Risks: lock ordering is intricate (`vm->lock`, vm dma-resv, external BO dma-resv, SVM notifier lock, exec queue locks); many helpers assume exact lock state. Error-unwind paths are complex around remap/unmap and async destruction. Fault mode and LR/preempt-fence mode intentionally diverge, so bugs often come from assuming one mode’s semantics in the other. Purged/purgeable BO handling and userptr invalidation retries can easily create stale mapping or unexpected `-EAGAIN/-ENODATA` behavior.

Study notes: start with `xe_vm_create()`, then the bind pipeline `vm_bind_ioctl_ops_create()` -> `vm_bind_ioctl_ops_parse()` -> `vm_bind_ioctl_ops_execute()` -> `ops_execute()`. For compute/LR VMs, study `xe_vm_add_compute_exec_queue()`, `wait_for_existing_preempt_fences()`, and `preempt_rebind_work_func()`. For fault-mode/SVM behavior, focus on `xe_vma_rebind()`, `xe_vm_range_rebind()/unbind()`, and the invalidation helpers.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm.h`
Purpose: public VM/VMA interface for the Xe driver. It exposes creation, lookup, binding, rebind, invalidation, snapshot, property/query ioctls, and the main inline accessors/macros used across the subsystem.

Important symbols/configuration: accessor helpers like `xe_vma_start()/size()/end()`, `xe_vma_bo()`, `xe_vma_is_userptr()/is_null()/is_cpu_addr_mirror()`, VM mode checks (`xe_vm_in_fault_mode()`, `xe_vm_in_lr_mode()`, `xe_vm_in_preempt_fence_mode()`), reservation helpers (`xe_vm_resv()`, `xe_vm_assert_held()`), and validation state helpers (`xe_vm_set_validating()`, `xe_vm_set_validation_exec()`).

Dependencies: mostly type declarations from `xe_vm_types.h`, `xe_bo_types.h`, DRM GPUVM types, and dma-resv/drm_exec abstractions.

Integration role: provides the common contract other Xe modules use to manipulate VM objects without reaching into layout details directly. The inline helpers encode important semantics, especially VMA classification and validation-state access.

Risks: many helpers are lock-sensitive and only advisory outside the documented lock regime. `xe_vma_end()` is effectively an exclusive end derived from `addr + range`, so callers must not treat it as inclusive. `xe_vm_has_valid_gpu_mapping()` is explicitly opportunistic and unsafe for strong correctness decisions without the stated locks.

Study notes: pair this header with `xe_vm_types.h`; the header tells you what the rest of the driver is allowed to assume about VM/VMA state and mode flags.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm_doc.h`
Purpose: in-tree design documentation for Xe VM behavior. It explains intended semantics for VM creation, bind/unbind, userptr, compute mode, fault mode, locking, and dma-resv slot usage.

Important symbols/configuration: documents user-visible flags and operations such as `DRM_XE_VM_CREATE_FLAG_*`, `DRM_XE_VM_BIND_OP_*`, `DRM_XE_VM_BIND_FLAG_IMMEDIATE`, scratch-page mode, fault mode, and preempt fences.

Dependencies: narrative only, but it maps directly onto the implementation in `xe_vm.c` and related SVM/PT/exec modules.

Integration role: this is the architecture reference for why the implementation uses hybrid CPU/GPU PT updates, preempt fences, deferred binds in fault mode, and the specific lock/resv ordering model.

Risks: documentation can drift from code, especially around newer madvise/purgeable logic or recent fault-mode behavior. Use it as intent, then verify details in `xe_vm.c`.

Study notes: the most useful sections for code reading are “Munmap semantics for unbinds”, “Compute mode”, “Fault mode”, “Locking”, and “dma-resv usage”; they explain most of the non-obvious control flow in the implementation.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm_madvise.c`
Purpose: implements VM madvise ioctl handling for per-range VMA memory attributes: preferred location, atomic policy, PAT index, and purgeable state. It also performs VMA splitting/collection and mapping invalidation when attributes change.

Important symbols/configuration: `xe_vm_madvise_ioctl()`, `get_vmas()`, `madvise_preferred_mem_loc()`, `madvise_atomic()`, `madvise_pat_index()`, `madvise_purgeable()`, `xe_bo_recompute_purgeable_state()`, `xe_vm_invalidate_madvise_range()`. The `madvise_funcs[]` dispatch table is the main type-to-handler mapping.

Dependencies: uses VM/VMA APIs from `xe_vm.*`, BO state from `xe_bo`, PAT rules from `xe_pat`, SVM/PT/TLB invalidation helpers, drm_exec for locking BOs, and the `drm_xe_madvise` UAPI.

Integration role: sits between userspace memory-advice policy and actual GPU mappings. It updates in-memory VMA/BO attributes, then zaps PTEs and flushes TLBs so later faults or accesses rebuild mappings with the new attributes.

Risks: attribute changes span both VMA-local and BO-global state, so correctness depends on holding `vm->lock` plus BO resv locks where required. Purgeable handling intentionally never “un-purges” a purged BO. PAT validation is security- and coherency-sensitive, especially around `XE_COH_NONE`, imported dma-bufs, and L2-flush-optimized devices. CPU-mirror/SVM ranges rely on notifier locking and range zapping rather than simple VMA invalidation.

Study notes: follow `xe_vm_madvise_ioctl()` top to bottom. The key branches are VMA collection/splitting, per-type validation, per-type mutation via `madvise_funcs[]`, then `xe_vm_invalidate_madvise_range()`. The purgeable-state aggregation logic is important because BO state depends on all VMAs, not just the current one.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm_madvise.h`
Purpose: small public header for the madvise ioctl entry point and BO purgeable-state recomputation helper.

Important symbols/configuration: `xe_vm_madvise_ioctl()` and `xe_bo_recompute_purgeable_state()`.

Dependencies: forward declarations only; implementation lives in `xe_vm_madvise.c`.

Integration role: lets other VM/BO code call purgeable recomputation, notably when VMA mappings are destroyed or madvise changes state.

Risks: the helper name is simple, but its locking contract is non-trivial and documented in the `.c` file; callers need BO resv held and stable VMA iteration conditions.

Study notes: use this header together with `xe_vm_madvise.c`; the interface is intentionally narrow.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm_types.h`
Purpose: core data-model header for Xe VM/VMA state. It defines the layout and flags for `xe_vm`, `xe_vma`, operation structs, memory attributes, and work/error-injection flags.

Important symbols/configuration: VMA flag bits (`XE_VMA_*`), `struct xe_vma_mem_attr`, `struct xe_vma`, `struct xe_userptr_vma`, `struct xe_vm`, `struct xe_vma_op`, `struct xe_vma_ops`, and VM flag bits (`XE_VM_FLAG_*`). The comments document lock ownership for fields like `tile_present`, `tile_invalidated`, `rebind_list`, validation state, and fault lists.

Dependencies: DRM GPUVM/GPUSVM, drm_pagemap, dma-resv, TLB invalidation types, PT types, userptr types, device types.

Integration role: this is the authoritative schema for all VM-related runtime state. `xe_vm.c` and `xe_vm_madvise.c` are essentially behavior built on this data model.

Risks: many fields have subtle lifetime/locking rules, especially shared lists/unions, deferred destruction callbacks, and the split between VM-local, BO-local, and notifier-protected state. `skip_invalidation` is a transient madvise-side optimization bit, so persistent assumptions around it would be unsafe.

Study notes: the field comments are high-value. Read `struct xe_vm` alongside the implementation paths that touch `preempt`, `exec_queues`, `validation`, and `faults`; those substructures explain most of the locking and mode-specific behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vram.c`
Purpose: probes and describes device local memory (VRAM/HBM) regions, including BAR visibility, usable size, per-tile offsets, and special flat-CCS calculations.

Important symbols/configuration: `xe_vram_probe()`, `xe_vram_region_alloc()`, `tile_vram_size()`, `determine_lmem_bar_size()`, `get_flat_ccs_offset()`, `vram_region_init()`, plus getters for IO start/size, DPA base, usable size, and physical size.

Dependencies: PCI BAR/resource APIs, MMIO register reads (`SG_TILE_ADDR_RANGE`, `GSMBASE`, flat CCS registers), SR-IOV VF helpers, TTM VRAM manager types, and tile/device topology.

Integration role: establishes the memory-region metadata that later BO placement, migration, and pagemap logic use. It also sets the shared and per-tile CPU mappings for visible VRAM.

Risks: hardware-specific sizing logic is platform-sensitive, especially DG1, flat CCS layouts, and SR-IOV VF offset synthesis. Small-BAR handling means `io_size` may be smaller than usable/physical size, so callers must not assume CPU visibility implies total capacity. `get_flat_ccs_offset()` depends on forcewake and exact register interpretation.

Study notes: the main flow is `xe_vram_probe()` -> per-tile `tile_vram_size()` -> `vram_region_init()`. Pay attention to the distinction between `actual_physical_size`, `usable_size`, and `io_size`; those are intentionally different.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vram.h`
Purpose: public VRAM probing/allocation/getter interface.

Important symbols/configuration: `xe_vram_probe()`, `xe_vram_region_alloc()`, and the region property getters.

Dependencies: minimal; consumers just need `struct xe_vram_region` forward declarations.

Integration role: lets device and memory-management code initialize and query VRAM region metadata without exposing layout details.

Risks: getters return `0` for invalid/null regions, which is convenient but can hide initialization bugs if callers do not separately validate presence.

Study notes: pair with `xe_vram_types.h` for structure meaning and with `xe_vram.c` for platform-specific population logic.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vram_freq.c`
Purpose: exposes per-tile VRAM frequency fuse points through sysfs on PVC platforms.

Important symbols/configuration: `xe_vram_freq_sysfs_init()`, `max_freq_show()`, `min_freq_show()`, sysfs group `"memory/freq0"`, and PCODE mailbox commands `PCODE_MBOX_FC_SC_READ_FUSED_P0/PN` for the HBM domain.

Dependencies: tile sysfs hierarchy, PCODE read helpers, platform gating via `xe->info.platform == XE_PVC`, and Linux sysfs/devm helpers.

Integration role: read-only telemetry/configuration surface for userspace inspection; it does not tune frequency, only reports fused min/max values.

Risks: PCODE reads can fail, and sysfs lifetime is tied to the tile kobject plus devm cleanup. The values are fuse points, not dynamic policy or current operating point; consumers must not misinterpret them.

Study notes: simple file. The key detail is that reported units are converted from 50 MHz steps to MHz before being emitted.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vram_freq.h`
Purpose: declaration header for VRAM frequency sysfs initialization.

Important symbols/configuration: `xe_vram_freq_sysfs_init()`.

Dependencies: only `struct xe_tile` is needed.

Integration role: lets tile/device init paths register the sysfs component when applicable.

Risks: none beyond the platform limitation being in the implementation rather than the prototype.

Study notes: this header is intentionally thin.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vram_types.h`
Purpose: defines the VRAM region data structure used by probing, placement, and optional pagemap migration support.

Important symbols/configuration: `struct xe_vram_region` fields `io_start`, `io_size`, `dpa_base`, `usable_size`, `actual_physical_size`, `mapping`, `ttm`, `placement`, and optional pagemap fields `migrate` / `dpagemap_cache`.

Dependencies: TTM VRAM manager types and optional DRM pagemap support under `CONFIG_DRM_XE_PAGEMAP`.

Integration role: captures the distinction between physical VRAM size, CPU-visible BAR window, and allocatable placement identity, which later memory-management code consumes.

Risks: the comments make clear that `io_size` can be much smaller than `usable_size`; code that assumes full CPU visibility would be wrong on small-BAR systems.

Study notes: use this structure as the vocabulary for interpreting `xe_vram.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vsec.c`
Purpose: registers Intel VSEC capabilities for supported Xe platforms and provides PMT telemetry reads for Battlemage-specific GUID-decoded regions.

Important symbols/configuration: static VSEC headers for BMG telemetry/crashlog, `xe_guid_decode()`, `xe_pmt_telem_read()`, `xe_vsec_init()`, and the `xe_pmt_cb` callback table. The GUID bitfield decoding selects record/capability and remapper offset.

Dependencies: Linux `intel_vsec` auxiliary framework, PCI/device plumbing, Xe MMIO base, runtime PM, and SoC remapper hooks (`xe->soc_remapper.set_telem_region`).

Integration role: bridges Xe device internals into the generic Intel VSEC/PMT ecosystem so external consumers can read telemetry/crashlog spaces using standardized plumbing.

Risks: currently platform-specific to BMG; unsupported GUID/device combinations fail early. Telemetry reads require runtime PM to be active and a configured remapper callback. The GUID decode logic is easy to break if future PMT layouts diverge.

Study notes: focus on `xe_guid_decode()` and `xe_pmt_telem_read()`. The VSEC registration path itself is straightforward once platform selection succeeds.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vsec.h`
Purpose: declaration header for VSEC initialization and PMT telemetry read callback.

Important symbols/configuration: `xe_vsec_init()` and `xe_pmt_telem_read()`.

Dependencies: minimal forward declarations.

Integration role: exposes the small surface needed by device init and VSEC callback registration.

Risks: none in the header itself; behavior is entirely implementation-driven.

Study notes: use with `xe_vsec.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wa.c`
Purpose: defines, processes, stores, and dumps Xe hardware workaround tables across device, GT, engine, LRC, and out-of-band categories using the RTP rule/action framework.

Important symbols/configuration: workaround tables `gt_was[]`, `engine_was[]`, `lrc_was[]`, generated OOB/device-OOB tables, processors `xe_wa_process_device_oob()`, `xe_wa_process_gt_oob()`, `xe_wa_process_gt()`, `xe_wa_process_engine()`, `xe_wa_process_lrc()`, allocators `xe_wa_device_init()/xe_wa_gt_init()`, dump helpers, and `xe_wa_apply_tile_workarounds()` for a small class of tile-level non-RTP workarounds.

Dependencies: `xe_rtp` rule engine, platform/step matching, register definitions, MMIO helpers, generated workaround lists, SR-IOV checks, and drm-managed allocations.

Integration role: this is the workaround catalog and activation engine. Other Xe code checks the active bitmaps or consumes the precomputed save/restore register lists to program hardware at the right lifecycle stage.

Risks: correctness depends on exact platform/version/step matching and on choosing the right workaround class (GT vs engine vs LRC vs OOB). Some entries intentionally skip readback verification or apply to “first render/compute” only; those constraints matter for resets and multi-engine setups. Generated OOB tables are build-time dependencies, so table drift can change runtime behavior without local source edits here.

Study notes: the top doc block is valuable. Read it with `xe_wa.h`; then inspect one path each for GT, engine, and LRC processing to understand how RTP tables become active bitmaps or save/restore lists.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wa.h`
Purpose: public interface and query macros for workaround processing and active OOB checks.

Important symbols/configuration: init/process/dump prototypes, `XE_GT_WA()`, `XE_DEVICE_WA()`, and `XE_DEVICE_WA_DISABLE()` macros.

Dependencies: relies on generated OOB enum names and the active bitmaps populated by `xe_wa.c`.

Integration role: lets other Xe modules ask “is workaround X active on this GT/device?” without embedding platform logic locally.

Risks: the macros assert that OOB bookkeeping was initialized first; calling them too early is a logic bug. They are for generated OOB workarounds only, not the GT/engine/LRC RTP tables.

Study notes: this header explains how non-central workaround call sites are expected to gate behavior.
