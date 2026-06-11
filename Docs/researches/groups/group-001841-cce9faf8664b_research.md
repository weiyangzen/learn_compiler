## `sources/bpf-next/drivers/gpu/drm/xe/xe_pat.c`
- Purpose: owns PAT selection, hardware programming, and dump formatting for multiple Xe GPU generations. It maps abstract cache levels/coherency/compression to platform-specific register encodings.
- Important symbols: per-platform tables (`xelp_pat_table`, `xehpc_pat_table`, `xelpg_pat_table`, `xe2_pat_table`, `xe3_*` variants), `struct xe_pat_ops`, `XE2_PAT()` encoder, `xe_pat_init_early()`, `xe_pat_init()`, `xe_pat_dump*_...()`, `xe_pat_index_get_*()` helpers.
- Dependencies/integration: uses `xe_device`/`xe_gt` platform detection, MMIO/MCR write helpers, GT type helpers, SR-IOV checks, forcewake for dumps, and exposes indices consumed by VM/page-table code (`xe->pat.idx[...]`).
- Risks/study notes: platform branching is strict and intentionally errors on unknown graphics versions; wrong table/index selection can corrupt caching/compression semantics subtly. Reserved Xe2/Xe3 entries are tracked with `.valid`; dumps annotate them. PTA/ATS programming differs by GT type and platform, so main/media asymmetry matters.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pat.h`
- Purpose: public PAT interface and PAT table entry definition.
- Important symbols: `struct xe_pat_table_entry { value, coh_mode, valid }`, coherency constants `XE_COH_NONE/1WAY/2WAY`, cache query APIs, `XE_PAT_INVALID_IDX`, `XE_L3_POLICY_*`.
- Dependencies/integration: consumed by PAT init/dump logic and by VM/PT code that needs PAT indices and coherency/compression metadata.
- Risks/study notes: `XE_COH_*` values are not raw hardware field values; callers should use accessors instead of decoding `value` ad hoc.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci.c`
- Purpose: central PCI probe/remove/PM glue and the static catalog of supported platforms, IP versions, engine masks, and feature flags.
- Important symbols: large `xe_device_desc` tables, graphics/media IP descriptor arrays, `pciidlist`, `read_gmdid()`, `handle_gmdid()`, `xe_info_init_early()`, `xe_info_init()`, `xe_pci_probe()`, suspend/runtime PM callbacks.
- Dependencies/integration: ties PCI IDs, GMD_ID MMIO, configfs feature gating, GT/tile allocation, display bring-up, PM init, REBAR resizing, SR-IOV hooks, survivability mode, and module params (`force_probe`).
- Risks/study notes: initialization is split into early static-desc setup and later GMDID-driven setup; VF GMDID reads bootstrap a temporary GT/GuC path very early. Probe ordering is deliberate: early MMIO/device probe must succeed before GT/tile allocation. Feature mismatches here propagate everywhere, including PAT choice and engine exposure.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci.h`
- Purpose: small PCI driver public header.
- Important symbols: `xe_register_pci_driver()`, `xe_unregister_pci_driver()`, `xe_pci_to_pf_device()`.
- Dependencies/integration: used by module init/exit and VF-to-PF lookup paths.
- Risks/study notes: header assumes `struct xe_device` is visible from includers even though only `pci_dev` is forward declared here.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_rebar.c`
- Purpose: resizes the LMEM BAR via PCI Resizable BAR support, optionally to a forced module-param size.
- Important symbols: `xe_pci_rebar_resize()`, `resize_bar()`, `LMEM_BAR`, `xe_modparam.force_vram_bar_size`.
- Dependencies/integration: called from PCI probe after early info init; uses PCI core helpers to query supported sizes, disable memory decoding temporarily, resize, and reassign bus resources.
- Risks/study notes: only runs when module param is nonnegative. It depends on a suitable large root-bus resource above 4G; otherwise logs BIOS/platform limitations. Failure is nonfatal and informational.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_rebar.h`
- Purpose: declaration for REBAR resize helper.
- Important symbols: `xe_pci_rebar_resize(struct xe_device *)`.
- Dependencies/integration: imported by PCI probe code.
- Risks/study notes: none beyond the resize helper’s platform sensitivity.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_sriov.c`
- Purpose: PF-side SR-IOV enable/disable orchestration for Xe VFs.
- Important symbols: `xe_pci_sriov_configure()`, `pf_enable_vfs()`, `pf_disable_vfs()`, `pf_link_vfs()`, `resize_vf_vram_bar()`, `xe_pci_sriov_get_vf_pdev()`.
- Dependencies/integration: coordinates PCI SR-IOV core, Xe SR-IOV provisioning/control/sysfs helpers, GuC engine activity accounting, runtime PM pinning, VF reset, and PF/VF device links for resume ordering.
- Risks/study notes: PF keeps an extra runtime PM ref while VFs exist because VFs lack PM capability. Error unwinding must undo provisioning and PM state. VF LMEM BAR size may be adjusted only on dGPU.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_sriov.h`
- Purpose: SR-IOV callback declarations with `CONFIG_PCI_IOV` stubs.
- Important symbols: `xe_pci_sriov_configure()`, `xe_pci_sriov_get_vf_pdev()`.
- Dependencies/integration: used by PCI driver registration and PF helper code.
- Risks/study notes: when SR-IOV is disabled in config, configure becomes a no-op stub returning `0`, so callers must already be conditioned on platform/support.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_types.h`
- Purpose: type definitions for platform/device/IP description tables consumed during probe.
- Important symbols: `struct xe_device_desc`, `struct xe_graphics_desc`, `struct xe_media_desc`, `struct xe_ip`, `struct xe_subplatform_desc`.
- Dependencies/integration: powers the static descriptor tables in `xe_pci.c`; fields mirror many `xe->info` capabilities and GT allocation properties.
- Risks/study notes: many bitfields are packed flags; incorrect population affects engine visibility, PM behavior, address-space size, SR-IOV support, and downstream feature selection.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pcode.c`
- Purpose: serializes mailbox communication with PCODE firmware and provides a narrow driver-facing API.
- Important symbols: `__pcode_mailbox_rw()`, `pcode_mailbox_status()`, `xe_pcode_write*_timeout()`, `xe_pcode_read()`, `xe_pcode_request()`, `xe_pcode_init_min_freq_table()`, `xe_pcode_ready()`, `xe_pcode_probe_early()`.
- Dependencies/integration: uses MMIO registers from `xe_pcode_api.h`, per-tile mutex, early probe, resume flow, and LLC-dependent frequency-table programming.
- Risks/study notes: mailbox access is lock-serialized and checks `skip_pcode`. `xe_pcode_request()` intentionally retries with preemption disabled after a short timeout to maximize request density. dGPU-only init-status polling can block for up to 3 minutes.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pcode.h`
- Purpose: public PCODE API declarations and convenience macros.
- Important symbols: read/write/request functions, `xe_pcode_write()` wrapper, `PCODE_MBOX(...)`.
- Dependencies/integration: included by PM and other firmware-facing subsystems.
- Risks/study notes: timeout units differ by API (`timeout_ms` vs mailbox helper semantics); callers should use exported wrappers rather than building mailbox traffic manually.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pcode_api.h`
- Purpose: internal register and mailbox command definitions for PCODE.
- Important symbols: `PCODE_MAILBOX`, `PCODE_DATA0/1`, error/status bits, min-frequency table commands, power/thermal/late-binding/frequency-config commands, scratch register bitfields.
- Dependencies/integration: consumed only by `xe_pcode.c` and likely other low-level firmware helpers.
- Risks/study notes: this is ABI-critical hardware encoding; bitfield meanings are platform/firmware facing and should not be duplicated elsewhere.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_platform_types.h`
- Purpose: canonical enums for Xe platforms and subplatforms.
- Important symbols: `enum xe_platform`, `enum xe_subplatform`.
- Dependencies/integration: used in device descriptors, platform checks, and feature selection like PAT tables.
- Risks/study notes: ordering is documented as graphics-version/chronological; code relying on equality is fine, but ordering assumptions should be treated carefully.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pm.c`
- Purpose: main system suspend/resume and runtime PM implementation, including D3cold policy and lockdep instrumentation.
- Important symbols: `xe_pm_suspend()/resume()`, `xe_pm_runtime_suspend()/resume()`, `xe_pm_runtime_get/put*()`, `xe_pm_d3cold_allowed_toggle()`, PM notifier callback, lockdep maps, `xe_pm_init*_...()`.
- Dependencies/integration: coordinates display, GT suspend paths, BO eviction/restore, IRQ, I2C, PXP, PCODE readiness, late-bind firmware, SR-IOV VF CCS, TTM VRAM usage, runtime PM core, and DMI quirking.
- Risks/study notes: this file is heavily concurrency-sensitive. It uses dummy lockdep maps to model deadlock-prone resume paths, tracks callback task to avoid recursive PM assertions, and distinguishes D3hot vs D3cold resume flows. Incorrect outer wakeref usage triggers warnings rather than hard failure.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pm.h`
- Purpose: PM API surface plus scope-guard helpers for runtime PM references.
- Important symbols: runtime PM accessors, `DEFAULT_VRAM_THRESHOLD`, `DEFINE_GUARD(...)` macros for scoped wakeref handling.
- Dependencies/integration: widely included by ioctl, debugfs, exec, and probe/remove code.
- Risks/study notes: the guard macros encode intended usage style; mixing manual get/put with guard-based ownership requires care.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pmu.c`
- Purpose: registers a perf PMU exposing GT residency/frequency and engine-activity counters.
- Important symbols: config bit masks, event IDs, `xe_pmu_event_init/read/start/stop`, sysfs event/format attribute groups, `set_supported_events()`, `xe_pmu_register()`.
- Dependencies/integration: depends on GT lookup, HW engine lookup, GuC engine activity, GuC PC frequency queries, forcewake, runtime PM, perf core, and SR-IOV PF function IDs.
- Risks/study notes: events are device-wide but parameterized by GT/engine/function. Forcewake refs are stored per event in `pmu_private` and released in destroy. Frequency events are instantaneous values, so accumulation logic differs from monotonic counters.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pmu.h`
- Purpose: PMU registration declaration with `CONFIG_PERF_EVENTS` stub.
- Important symbols: `xe_pmu_register(struct xe_pmu *)`.
- Dependencies/integration: called during device bring-up if perf is enabled.
- Risks/study notes: VF devices short-circuit in implementation, not in this header.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pmu_types.h`
- Purpose: PMU state container definition.
- Important symbols: `struct xe_pmu { base, registered, name, supported_events }`, `XE_PMU_MAX_GT`.
- Dependencies/integration: embedded in `xe_device`, consumed by PMU registration and event handling.
- Risks/study notes: supported events are a bitmap keyed by small event IDs; visibility helpers assume that encoding.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence.c`
- Purpose: implements a DMA fence that completes when an exec queue has been preempted/suspended.
- Important symbols: `preempt_fence_work_func()`, `preempt_fence_enable_signaling()`, `xe_preempt_fence_alloc/free/arm/create()`, `xe_fence_is_xe_preempt()`.
- Dependencies/integration: uses exec-queue ops (`suspend`, `suspend_wait`, `reset_status`), VM rebind worker queueing, and a global ordered preempt workqueue.
- Risks/study notes: work callback keeps execution inside `dma_fence_begin_signalling()` critical section on purpose because blocking that ordered workqueue can stall unrelated preempt fences. `-EAGAIN` from `suspend_wait()` causes requeue/retry.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence.h`
- Purpose: public API for allocation/arming plus helpers to move unarmed fences through lists.
- Important symbols: create/alloc/free/arm prototypes, `to_preempt_fence()`, `xe_preempt_fence_link()`, `to_preempt_fence_from_link()`, `xe_fence_is_xe_preempt()`.
- Dependencies/integration: used by VM/preemption paths that stage then arm fences later.
- Risks/study notes: lifecycle is split: unarmed fences must be freed manually, armed fences become normal DMA-fence objects released via `dma_fence_put()`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence_types.h`
- Purpose: structure layout for preempt fences.
- Important symbols: `struct xe_preempt_fence { dma_fence base, link, q, preempt_work, lock, error }`.
- Dependencies/integration: backing storage for preempt-fence API.
- Risks/study notes: `link` is only for unarmed bookkeeping; after arming, fence sequencing is owned by DMA-fence semantics.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_printk.h`
- Purpose: Xe-specific logging wrappers and `drm_printer` adapters.
- Important symbols: `xe_err/warn/info/dbg`, WARN wrappers, `xe_err_printer()`, `xe_info_printer()`, `xe_dbg_printer()`.
- Dependencies/integration: wraps DRM logging around `xe_device`; printer helpers let subsystems dump via DRM printer callbacks into standard Xe logs.
- Risks/study notes: `xe_dbg_printer()` deliberately rewrites origin handling because plain `xe_dbg()` annotations are not useful through printer indirection.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_psmi.c`
- Purpose: debugfs support for PSMI capture buffers, mainly allocating pinned contiguous VRAM buffers and exposing their physical addresses.
- Important symbols: `xe_psmi_init()`, `xe_psmi_debugfs_register()`, `psmi_resize_object()`, debugfs `capture_addr`, `capture_region_mask`, `capture_size` handlers.
- Dependencies/integration: uses configfs enable flag, GEM BO allocation/pinning helpers, per-device `xe->psmi` state, and DRM debugfs.
- Risks/study notes: only VRAM-backed buffers are supported here; SMEM selection is explicitly rejected. Region mask cannot change while buffers are allocated. Physical-address exposure is intentional for the userspace capture tool.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_psmi.h`
- Purpose: PSMI init/debugfs declarations.
- Important symbols: `xe_psmi_init()`, `xe_psmi_debugfs_register()`.
- Dependencies/integration: called from device init/debugfs registration paths.
- Risks/study notes: behavior is gated at runtime by configfs, not by compile-time stubs.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt.c`
- Purpose: the core Xe GPU page-table builder/updater. It allocates PT objects, stages bind/unbind operations, manages shared-vs-private PT updates, zaps mappings, and submits PT updates plus TLB invalidation/page-reclaim jobs.
- Important symbols: `struct xe_pt_dir`, `xe_pt_create/populate_empty/destroy/clear`, `xe_pt_stage_bind()` and walk callbacks, `xe_pt_stage_unbind()`, `xe_pt_update_ops_prepare/run/fini/abort()`, `xe_pt_zap_ptes*()`, PRL generation helpers, commit/abort helpers for staged PT state.
- Dependencies/integration: sits between VM/VMA/SVM abstractions and lower migrate/TLB invalidation/job infrastructure; uses PAT indices, BO placement, userptr/SVM notifier locking, exec queues, DMA-resv fencing, page reclaim assist, and per-tile PT roots.
- Risks/study notes: this is the highest-risk file in the set. Key complexities are shared PT staging, rebind vs bind semantics, scratch/null/purged BO handling, compact 64K L0 tables, atomic-access bits, and dependency ordering against VM/range fences. Locking contracts are explicit and differ for normal VMA, userptr, and SVM range paths.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt.h`
- Purpose: public PT API for creation, destruction, update op execution, and PTE zapping.
- Important symbols: `MAX_HUGEPTE_LEVEL`, `xe_pt_write`, PT lifecycle and update-op function declarations.
- Dependencies/integration: included by VM/migrate code.
- Risks/study notes: callers are expected to satisfy locking and deferred-put rules enforced inside `xe_pt.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt_types.h`
- Purpose: page-table core types and PT update operation descriptors.
- Important symbols: `enum xe_cache_level`, `struct xe_pt`, `struct xe_pt_ops`, `struct xe_pt_entry`, `struct xe_vm_pgtable_update`, `struct xe_vm_pgtable_update_op`, `struct xe_vm_pgtable_update_ops`.
- Dependencies/integration: shared contract between PT builder, VM, migrate, and hardware-specific PTE/PDE encoders.
- Risks/study notes: `xe_pt_ops` abstracts hardware encoding; cache-level enum values are driver-level selectors, not hardware bit patterns. Update-op structs embed fixed-size arrays sized to `XE_VM_MAX_LEVEL * 2 + 1`, matching staging logic assumptions in `xe_pt.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt_walk.c`
- Purpose: generic GPU page-table walker over arbitrary level counts/shifts.
- Important symbols: `xe_pt_walk_range()`, `xe_pt_walk_shared()`, internal helpers `xe_pt_addr_end()` and `xe_pt_next()`.
- Dependencies/integration: used by PT bind/unbind/zap logic through callback ops in `xe_pt.c`.
- Risks/study notes: `shared_pt_mode` changes traversal semantics significantly by skipping private entries and additionally invoking callbacks for the root. Callbacks control descent through `enum page_walk_action`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt_walk.h`
- Purpose: generic walker types, callbacks, and address/offset helpers.
- Important symbols: `struct xe_ptw`, `struct xe_pt_walk`, `struct xe_pt_walk_ops`, `xe_pt_covers()`, `xe_pt_num_entries()`, `xe_pt_offset()`.
- Dependencies/integration: foundational header for `xe_pt.c` and any other GPU PT walker consumers.
- Risks/study notes: `walk->shifts` may change during traversal, which `xe_pt.c` uses for compact-vs-normal L0 tables; helpers therefore must always be interpreted relative to the current walk state.
