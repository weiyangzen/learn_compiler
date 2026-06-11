## `sources/bpf-next/drivers/gpu/drm/xe/xe_migrate.c`
- Purpose: implements the Xe migration backend: a dedicated migration VM, migration exec queue, and batch-buffer emitters for BO copy, clear, VRAM<->SRAM transfer, CCS metadata handling, GPU page-table updates, and limited GPU-assisted CPU memory access.
- Important symbols/configuration: `struct xe_migrate` holds the queue, self-referential PT BO, batch base offsets, suballoc manager, last fence, and dGPU chunk sizing; key constants include `NUM_PT_SLOTS`, `NUM_KERNEL_PDE`, `IDENTITY_OFFSET`, `MAX_PREEMPTDISABLE_TRANSFER`, `MAX_CCS_LIMITED_TRANSFER`, and `MAX_PTE_PER_SDI`; major paths are `xe_migrate_init()`, `__xe_migrate_copy()`, `xe_migrate_clear()`, `xe_migrate_update_pgtables()`, `xe_migrate_vram()`, and `xe_migrate_access_memory()`.
- Dependencies/integration/risks: tightly coupled to `xe_vm`, PT encode ops, `xe_bb`, `xe_sched_job`, `xe_exec_queue`, `xe_bo`, `drm_suballoc_manager`, fences, and platform capability checks (`flat_ccs`, USM, dGPU/iGPU, graphics version); correctness depends on chunk sizing, identity-map decisions, CCS aux-state copying, TLB invalidation ordering, and `job_mutex` serialization around the migrate queue.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_migrate.h`
- Purpose: public interface for the migration layer and PT-update callback contract.
- Important symbols/configuration: `enum xe_migrate_copy_dir`; `struct xe_migrate_pt_update_ops` with `populate`, `clear`, `pre_commit`; `struct xe_migrate_pt_update` carrying VMA ops, jobs, and tile id; exported entry points for copy, resolve, clear, PT updates, VRAM migration, CCS RW setup, wait, and job-lock helpers.
- Dependencies/integration/risks: this header is the bridge between VM/bind code and the migrate engine; the callback API assumes callers understand whether updates are CPU-side or GPU-side and whether synchronization must flow through `job`/TLB invalidation jobs.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_migrate_doc.h`
- Purpose: design note for the migrate layer rather than executable code.
- Important symbols/configuration: documents the special self-referential migration VM, the reserved PT slots for copy/clear and bind work, and the two-batch model for bind and copy/clear jobs with ring-driven TLB invalidation between phases.
- Dependencies/integration/risks: useful for reading `xe_migrate.c`; it explains why async bind suballocation exists and why copy/clear are chunked, but some comments are stale or forward-looking (`TODO`, “future work”), so implementation should be treated as authoritative.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio.c`
- Purpose: owns BAR mapping and raw register access helpers for Xe MMIO, including multi-tile BAR partitioning, SR-IOV VF indirection, 64-bit read helpers, and polling waits.
- Important symbols/configuration: `xe_mmio_probe_early()` maps the full `GTTMMADR_BAR`; `xe_mmio_probe_tiles()` partitions remote tiles at `SZ_16M`; read/write helpers (`xe_mmio_read32`, `xe_mmio_write32`, etc.) all route through `xe_mmio_adjusted_addr()`; `xe_mmio_read64_2x32()` stabilizes upper/lower dword reads; `xe_mmio_wait32[_not]()` implements exponential-backoff polling.
- Dependencies/integration/risks: depends on PCI BAR layout, MMIO tracing, workarounds (`mmio_flush_pending_writes()`), MCR/SR-IOV helpers, and per-tile setup; address adjustment, VF-vs-PF access routing, and timeout semantics are central study points.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio.h`
- Purpose: declaration layer for MMIO probe/setup and register access helpers.
- Important symbols/configuration: exports BAR probe functions, read/write/wait APIs, `xe_mmio_in_range()`, and inline `xe_mmio_adjusted_addr()` which applies `adj_offset` below `adj_limit`.
- Dependencies/integration/risks: small header, but `xe_mmio_adjusted_addr()` is the key policy hook for remapped register windows and is assumed by all accessors.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio_gem.c`
- Purpose: exposes selected MMIO physical regions to userspace through a synthetic GEM object with an mmap offset.
- Important symbols/configuration: `struct xe_mmio_gem` stores `phys_addr`; `xe_mmio_gem_create()` validates page alignment, initializes a private GEM object, allocates an mmap fake offset, and grants VMA access to a DRM file; mmap is deferred to `xe_mmio_gem_vm_fault()`, which inserts PFNs for the full VMA, or a shared zero page via `xe_mmio_gem_vm_fault_dummy_page()` if `drm_dev_enter()` fails.
- Dependencies/integration/risks: depends on GEM/VMA-node infrastructure and raw PFN insertion; security is explicitly called out in the doc comment, and correctness relies on exposing only safe page-aligned register ranges and requiring exact-size shared mappings.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio_gem.h`
- Purpose: minimal API for creating, querying, and destroying MMIO-backed GEM wrappers.
- Important symbols/configuration: `xe_mmio_gem_create()`, `xe_mmio_gem_mmap_offset()`, `xe_mmio_gem_destroy()`.
- Dependencies/integration/risks: intentionally opaque; callers must manage lifecycle and hand the fake offset to userspace correctly.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio_types.h`
- Purpose: shared type definitions for MMIO regions and register ranges.
- Important symbols/configuration: `struct xe_mmio` carries tile backpointer, iomap base, optional `sriov_vf_gt`, exposed register-space size, and address-adjustment fields; `struct xe_mmio_range` is a simple inclusive interval.
- Dependencies/integration/risks: many subsystems store per-tile or per-GT MMIO views here; `regs_size` and adjustment fields define what part of a larger BAR map is logically valid.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mocs.c`
- Purpose: programs platform-specific MOCS/L3 cache control tables and exposes a dump path.
- Important symbols/configuration: large static `xe_mocs_entry` tables per platform, `struct xe_mocs_info` describing register counts and preferred indices (`uc_index`, `wb_index`, `unused_entries_index`), `get_mocs_settings()` platform switch, `xe_mocs_init_early()` for cached index publication, `xe_mocs_init()` for MMIO/MCR programming, and `xe_mocs_dump()` for runtime inspection.
- Dependencies/integration/risks: depends on GT MMIO/MCR writes, forcewake, runtime PM, and platform IDs; reserved/unused entries are deliberately programmed, VF mode skips initialization, and choosing the wrong table/index would affect cacheability semantics across the driver.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mocs.h`
- Purpose: declares the MOCS init and dump entry points.
- Important symbols/configuration: `xe_mocs_init_early()`, `xe_mocs_init()`, `xe_mocs_dump()`.
- Dependencies/integration/risks: tiny surface, but these APIs are consumed early in GT bring-up before clients use cache indices such as `gt->mocs.uc_index`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_module.c`
- Purpose: top-level module setup/teardown and module-parameter registration for the Xe driver.
- Important symbols/configuration: global `xe_modparam` defaults, many `module_param_named[_unsafe]` definitions (`force_execlist`, firmware paths, `max_vfs`, `wedged_mode`, `svm_notifier_size`), `init_funcs[]` ordered initialization list, `xe_init()` unwind-on-failure loop, and `xe_exit()` reverse-order teardown.
- Dependencies/integration/risks: orchestrates configfs, HW fence, sched-job module init, PCI registration, observation sysctl, and PM module init; the init ordering and unwind behavior are the key integration details.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_module.h`
- Purpose: shared definition of the module parameter state.
- Important symbols/configuration: `struct xe_modparam` fields mirror the registered parameters, including optional `max_vfs` under `CONFIG_PCI_IOV`.
- Dependencies/integration/risks: consumers read global `xe_modparam`; field naming must stay aligned with module parameters in `xe_module.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_nvm.c`
- Purpose: registers an auxiliary NVM device for internal GSC/flash access on supported platforms.
- Important symbols/configuration: platform-specific helpers `xe_nvm_non_posted_erase()` and `xe_nvm_writable_override()` read MMIO/PCODE/HECI bits; `xe_nvm_init()` allocates `intel_dg_nvm_dev`, fills two BAR resource windows (`GEN12_GUNIT_NVM_*`, `GEN12_DEBUG_NVM_*`), sets region metadata, and registers an `auxiliary_device`; `xe_nvm_fini()` tears it down.
- Dependencies/integration/risks: gated by `xe->info.has_gsc_nvm` and disabled for SR-IOV VFs; correctness depends on platform-specific register choices and BAR offset calculations, and unknown platforms currently log an error and treat writable override conservatively.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_nvm.h`
- Purpose: declaration for NVM auxiliary-device initialization.
- Important symbols/configuration: single public API `xe_nvm_init(struct xe_device *xe)`.
- Dependencies/integration/risks: simple entry point, but hidden implementation assumes PCI-backed Xe devices with GSC NVM support.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_oa.c`
- Purpose: full OA/observation implementation: dynamic OA configs, OA/OAM/MERT unit discovery, privileged stream opening, sampling/query stream control, OA buffer read/poll/mmap paths, and MMIO/batch programming of metric sets.
- Important symbols/configuration: core types are `xe_oa_config`, `xe_oa_open_param`, `xe_oa_config_bo`, `xe_oa_fence`; important tables are `oa_formats[]` plus many valid-register range tables; major flows are stream open (`xe_oa_stream_open_ioctl()`), config add/remove, metric-set enable/disable, OA buffer management (`xe_oa_buffer_check_unlocked()`, `xe_oa_read()`), and OA unit initialization (`xe_oa_init_oa_units()`).
- Dependencies/integration/risks: integrates with `xe_mmio`, forcewake/runtime PM, exec queues and BB submission, DRM syncobjs, sysfs, observation ioctls, and per-platform register programming; risks are high because of exclusive-stream enforcement, privilege gating, per-generation register allowlists, delayed NOA programming fence semantics, preemption/timeslice mutation, and circular-buffer landing assumptions.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_oa.h`
- Purpose: public OA/observation API surface.
- Important symbols/configuration: exports init/register, stream-open/config ioctls, OA timestamp frequency query, and OA-unit lookup for engines.
- Dependencies/integration/risks: this is the narrow interface used by the higher-level observation layer and possibly engine code that needs OA unit IDs.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_oa_types.h`
- Purpose: shared type definitions for OA formats, OA units, device-level OA state, OA buffer state, and per-stream runtime state.
- Important symbols/configuration: `enum xe_oa_format_name`, `struct xe_oa_format`, `struct xe_oa_regs`, `struct xe_oa_unit`, `struct xe_oa`, `struct xe_oa_buffer`, and `struct xe_oa_stream`; `DEFAULT_XE_OA_BUFFER_SIZE` is `SZ_16M`.
- Dependencies/integration/risks: this file encodes the ownership model for OA streams, syncs, buffers, forcewake refs, and per-GT OA-unit arrays; reading it first makes `xe_oa.c` much easier.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_observation.c`
- Purpose: top-level observation ioctl dispatcher and sysctl registration for privileged access control.
- Important symbols/configuration: `xe_observation_paranoid` defaults to true; `xe_observation_ioctl()` routes by `observation_type` and `observation_op` to OA or EU-stall handlers; `xe_observation_sysctl_register()` publishes `/proc/sys/dev/xe/observation_paranoid`.
- Dependencies/integration/risks: small but policy-critical; nonzero `extensions` at the top-level ioctl are rejected, and access control for OA flows is partly driven by the exported sysctl.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_observation.h`
- Purpose: declarations for observation dispatch and sysctl lifecycle.
- Important symbols/configuration: exposes `xe_observation_paranoid`, ioctl dispatcher, and sysctl register/unregister helpers.
- Dependencies/integration/risks: mostly a policy header shared by observation-capable subsystems.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_page_reclaim.c`
- Purpose: helper layer for page reclaim lists (PRLs), treated as an extension of TLB invalidation.
- Important symbols/configuration: `xe_page_reclaim_skip()` suppresses PRL work for null VMAs and PAT encodings with transient-display L3 policy; `xe_page_reclaim_create_prl_bo()` suballocates a GGTT-backed BO from the tile reclaim pool and copies the PRL entries into it; list lifecycle helpers initialize, allocate, and invalidate PRLs; completion handler delegates to `xe_guc_tlb_inval_done_handler()`.
- Dependencies/integration/risks: depends on PAT decoding, suballoc/SA BOs, tile reclaim pools, GT stats, and TLB invalidation fencing; PRLs are capped to one 4K page and invalidation semantics rely on `entries == NULL` / `num_entries == XE_PAGE_RECLAIM_INVALID_LIST`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_page_reclaim.h`
- Purpose: PRL data structures, entry bitfield definitions, lifecycle helpers, and abort macro.
- Important symbols/configuration: `struct xe_guc_page_reclaim_entry` packs validity, size, and physical address fields into one qword; `struct xe_page_reclaim_list` tracks `entries` and `num_entries`; inline helpers identify new/valid lists and refcount the backing page; `xe_page_reclaim_list_abort()` invalidates, bumps a GT stat, and logs.
- Dependencies/integration/risks: the bitfield layout is ABI-like with GuC-facing meaning; the backing store is page-granular and lifetime is managed via `get_page`/`put_page`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pagefault.c`
- Purpose: implements the consumer side of Xe page-fault handling: queueing faults, looking up VM/VMA state, validating or migrating memory, rebinding mappings, and acknowledging completion back to the producer.
- Important symbols/configuration: `xe_pagefault_entry_size()` rounds the struct to a power of two for queue math; `xe_pagefault_handle_vma()` does validate/migrate/rebind under VM and dma-resv locking; `xe_pagefault_service()` resolves ASID to VM and checks permissions; queue helpers manage a per-device workqueue and per-shard ring buffers; `xe_pagefault_reset()` squashes pending faults for a resetting GT.
- Dependencies/integration/risks: depends on USM ASID maps, `xe_vm`, `xe_vma`, validation contexts, BO migration, SVM/userptr handling, and producer `ack_fault()` callbacks; major risks are queue overflow, lock ordering, scratch-vs-nonscratch behavior for purged/DONTNEED BOs, and best-effort handling of prefetch faults.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pagefault.h`
- Purpose: public entry points for page-fault subsystem init, reset, and fault submission.
- Important symbols/configuration: `xe_pagefault_init()`, `xe_pagefault_reset()`, `xe_pagefault_handler()`.
- Dependencies/integration/risks: thin façade over the consumer queue implementation; producers only see this API plus the types in `xe_pagefault_types.h`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pagefault_types.h`
- Purpose: shared types for page-fault producers and the consumer queue.
- Important symbols/configuration: access/fault enums, `struct xe_pagefault_ops` with `ack_fault()`, compact 64-byte `struct xe_pagefault` split into consumer and producer substructures, and `struct xe_pagefault_queue` with byte-based `head`/`tail` plus worker.
- Dependencies/integration/risks: this file defines the contract between hardware/firmware-facing producers and the software consumer; packed bit usage in `access_type` and `fault_type_level`, plus the embedded producer message buffer, are the main study points.
