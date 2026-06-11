## `sources/bpf-next/drivers/gpu/drm/i915/i915_driver.c`
Purpose and integration: top-level DRM/i915 driver orchestration. It builds the probe/remove/suspend/resume lifecycle across software-only init (`i915_driver_early_probe()`), MMIO bring-up (`i915_driver_mmio_probe()`), hardware init (`i915_driver_hw_probe()`), userspace registration (`i915_driver_register()`), and symmetric teardown. It also defines the exported `drm_driver`, file ops, ioctl table, PM callbacks, switcheroo hooks, and the display parent interface that connects display code back into i915 GEM/GT/HDCP/PXP/DSB services.

Important symbols/config: `i915_workqueues_init()` creates ordered and unordered per-device workqueues; `intel_detect_preproduction_hw()` taints early stepping hardware; `sanitize_gpu()` resets engines before reuse; `i915_set_dma_info()` programs DMA/coherent masks with platform quirks; `i915_pcode_init()` and `i915_enable_g8()` handle PCODE setup; `i915_ioctls[]` is the uAPI dispatch surface; `i915_pm_ops` wires system/runtime PM; `i915_drm_driver` enables GEM/render/modeset/atomic/syncobj features. Dependencies span DRM core, PCI/ACPI/PM, display submodules, GT/GEM/uncore/PXP/GVT/vGPU, and sysfs/debugfs/hwmon.

Risks and study notes: ordering is the main hazard. Error paths unwind partially initialized subsystems across GT, display, GEM, GGTT, opregion, MSI, and runtime PM; mistakes here can leak resources or leave hardware active. Suspend/resume paths are split into prepare/suspend/late/noirq/early/complete and differ again for runtime PM and switcheroo, so state assumptions are subtle. Many feature gates are platform macros from `i915_drv.h`; when reading behavior, always track `GRAPHICS_VER()`, `HAS_*`, and `intel_vgpu_*` checks.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_driver.h`
Purpose and integration: small public header for the driver entrypoints used by neighboring i915 code. It exposes probe/remove/shutdown, switcheroo suspend/resume, PM ops, IOMMU status printing, and the display parent interface accessor.

Important symbols/config: `DRIVER_NAME` and `DRIVER_DESC` are shared identifiers; `extern const struct dev_pm_ops i915_pm_ops` ties into PCI/device PM registration; `i915_driver_parent_interface()` exports the callback table defined in `i915_driver.c`.

Risks and study notes: this header is intentionally thin; the substantive semantics live in `i915_driver.c`. When tracing integration, pair each declaration here with its lifecycle stage there.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_drm_client.c`
Purpose and integration: per-open-client accounting object for fdinfo and internal object/context tracking. It allocates/frees `struct i915_drm_client`, tracks context membership, and under `CONFIG_PROC_FS` collects object memory/runtime statistics surfaced through `i915_drm_client_fdinfo()`.

Important symbols/config: `obj_meminfo()` aggregates private/shared/resident/active/purgeable bytes per memory region; `show_meminfo()` walks both public GEM handles and client-owned internal objects via RCU; `show_client_class()` sums engine runtime by uABI engine class using `past_runtime[]` plus live contexts; object tracking uses `i915_drm_client_add_object()`, `remove_object()`, and `add_context_objects()`.

Risks and study notes: concurrency is central. Public objects are protected by `file->table_lock`; internal object lists use `objects_lock` plus RCU and `i915_gem_object_get_rcu()`. Accounting depends on object region IDs and reservation fence state, so it is observational rather than authoritative scheduling state. This file is mostly instrumentation, not core execution logic.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_drm_client.h`
Purpose and integration: defines `struct i915_drm_client` and the small lifetime/accounting API used by file-private and context/object code. It bridges per-client runtime accounting into fdinfo and object ownership tracking.

Important symbols/config: `kref`, `ctx_lock`, `ctx_list`, optional `objects_lock`/`objects_list`, and `past_runtime[I915_LAST_UABI_ENGINE_CLASS + 1]`. Inline `i915_drm_client_get()/put()` manage lifetime; `CONFIG_PROC_FS` controls whether object tracking functions are real or no-op stubs.

Risks and study notes: the compile-time split matters. Code that depends on internal object accounting silently becomes inert without `CONFIG_PROC_FS`, so fdinfo behavior is configuration-dependent. `I915_LAST_UABI_ENGINE_CLASS` is derived from the uAPI enum and sizes `past_runtime[]`.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_drv.h`
Purpose and integration: central private driver header. It defines `struct drm_i915_private`, major sub-structures (`i915_dsm`, `i915_gem_mm`, `i915_virtual_gpu`), core accessors (`to_i915()`, `to_gt()`), and a large platform/feature macro layer used across the driver.

Important symbols/config: `drm_i915_private` aggregates DRM core state, display pointer, runtime/device info, uncore, vGPU/GVT, GMCH, engine registries, workqueues, GEM/MM state, runtime PM, GT pointers, PMU, TTM device, and many locks/lists. Macros such as `GRAPHICS_VER()`, `IS_*`, `HAS_*`, `INTEL_PPGTT()`, and subplatform helpers encode most platform dispatch decisions visible elsewhere. `INTEL_DISPLAY_MEMBER_STATIC_ASSERT` expectations from `i915_driver.c` rely on `drm` followed by `display`.

Risks and study notes: this header is the semantic backbone of the subset. Many behaviors in other files are opaque without expanding these macros. Changes here are high blast-radius: field layout, feature flags, or platform predicates can alter probe, ioctl exposure, PM, memory management, and error capture everywhere.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_dsb_buffer.c`
Purpose and integration: implements the display-side DSB buffer backend exposed through `i915_display_dsb_interface`. It creates a GGTT-pinned command buffer that display code can write/read/fill and then flush for hardware consumption.

Important symbols/config: private `struct intel_dsb_buffer` stores mapped CPU pointer, VMA, and buffer size; `intel_dsb_buffer_create()` allocates either LMEM contiguous storage or internal memory, pins into GGTT, WC-maps it, and returns an opaque buffer; interface methods provide GGTT offset, indexed read/write/fill, cleanup, and `flush_map`.

Risks and study notes: `intel_dsb_buffer_fill()` uses `memset()` with a `u32 val`, so it fills bytes, not 32-bit words; callers must expect byte-repeated semantics. Allocation path diverges on `HAS_LMEM()`, and cleanup assumes VMA/map ownership via `i915_vma_unpin_and_release(..., I915_VMA_RELEASE_MAP)`. This is a thin adapter layer over GEM/VMA primitives.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_dsb_buffer.h`
Purpose and integration: declaration-only header exporting `i915_display_dsb_interface` to display code.

Important symbols/config: the sole symbol is `extern const struct intel_display_dsb_interface i915_display_dsb_interface;`.

Risks and study notes: semantics live entirely in `i915_dsb_buffer.c`; this header just marks the interface boundary.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_edram.c`
Purpose and integration: detects platform eDRAM presence/size during early hardware probe. The result feeds capability macros like `HAS_EDRAM()`/`HAS_WT()` used elsewhere.

Important symbols/config: `i915_edram_detect()` gates on Haswell/Broadwell/gen9+, reads `HSW_EDRAM_CAP`, checks `EDRAM_ENABLED`, and sets `i915->edram_size_mb`; pre-gen9 returns a fixed 128MB, while gen9+ derives size via `gen9_edram_size_mb()` from capability bitfields.

Risks and study notes: this is intentionally read-only because GT funcs are not yet fully set up. Size derivation is platform-generation dependent and intentionally coarse on older hardware. Logging is via `drm_info()` once detected.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_edram.h`
Purpose and integration: forward declaration header for eDRAM detection.

Important symbols/config: exports `void i915_edram_detect(struct drm_i915_private *i915);`.

Risks and study notes: include guard name is `__I915_DRAM_H__`, which is slightly inconsistent with filename `i915_edram.h`; functionally harmless here but worth noticing during grep-based navigation.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_file_private.h`
Purpose and integration: defines `struct drm_i915_file_private`, the per-DRM-file state attached in `i915_gem_open()` and later reclaimed in `i915_driver_postclose()`.

Important symbols/config: fields include owning `i915`, `file/rcu` union for deferred free, `proto_context_lock`, `proto_context_xa`, `context_xa`, `vm_xa`, engine selection state, hang-ban accounting (`ban_score`, `hang_timestamp`), and `client` pointer to `i915_drm_client`. The long comments explain the proto-context design that delays full GEM context creation until first real use.

Risks and study notes: the proto-context mechanism is a key race-avoidance pattern for mutable context parameters; the global `proto_context_lock` intentionally serializes all proto-context operations. The `file/rcu` union explains why postclose uses `kfree_rcu()` rather than immediate free.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_freq.c`
Purpose and integration: helper functions to decode legacy chipset FSB and memory strap frequencies from uncore/MCHBAR registers.

Important symbols/config: `i9xx_fsb_freq()` decodes `CLKCFG`; mobile/Pineview and desktop paths use different strap constants. `ilk_fsb_freq()` reads `CSIPLL0`, and `ilk_mem_freq()` reads `DDRMPLL1`. Unknown values log debug output or fall back to defaults.

Risks and study notes: comments explicitly say these are strap-state decoders, not guaranteed actual runtime frequencies. The functions are platform-specific helpers; they do not validate broader power-state or silicon quirks.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_freq.h`
Purpose and integration: prototypes for the legacy frequency decoding helpers.

Important symbols/config: exports `i9xx_fsb_freq()`, `ilk_fsb_freq()`, and `ilk_mem_freq()`.

Risks and study notes: this header is simple; consumers need to know which generation-specific helper applies.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem.c`
Purpose and integration: core GEM implementation for aperture accounting, object unbind, CPU/GGTT pread/pwrite ioctls, mmap-related GGTT pin helpers, madvise handling, runtime suspend cleanup, GEM init/teardown, and per-file open setup.

Important symbols/config: `i915_gem_get_aperture_ioctl()` reports GGTT space minus pinned VMAs; `i915_gem_object_unbind()` walks object VMAs with runtime PM protection and optional async/trylock/barrier behavior; `i915_gem_pread_ioctl()` and `i915_gem_pwrite_ioctl()` choose object-specific ops, shmem, or GGTT fallback paths with gen restrictions; `i915_gem_object_ggtt_pin[_ww]()` is the core GGTT pin path; `i915_gem_init()` initializes GT firmware/PAT/GGTT/engines and tolerates `-EIO` by wedging GPUs for KMS survival; `i915_gem_open()` allocates `drm_i915_file_private` plus `i915_drm_client`.

Risks and study notes: this file mixes fast paths with complex fallback behavior. Pread/pwrite are explicitly unsupported on most gen12+ platforms except Tiger Lake, and the fast GGTT write path can intentionally return `-EFAULT` to fall back. Unbind/WW logic crosses object locks, VM refs, RCU barriers, and runtime PM. Error handling in `i915_gem_init()` is intentionally nonstandard because `-EIO` means “keep display alive with wedged GPU,” not ordinary init failure.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem.h`
Purpose and integration: public GEM-private header for the subset. It declares GEM init/open/unbind/GGTT pin/runtime suspend/driver lifecycle functions and defines debug/trace macros and unbind flag bits.

Important symbols/config: `I915_GEM_GPU_DOMAINS` composes GPU cache domains; `I915_GEM_OBJECT_UNBIND_*` flags match `i915_gem_object_unbind()` behavior; `GEM_BUG_ON`, `GEM_WARN_ON`, and trace helpers compile differently under `CONFIG_DRM_I915_DEBUG_GEM` and `CONFIG_DRM_I915_TRACE_GEM`; `GEM_QUIRK_PIN_SWIZZLED_PAGES` is a feature quirk used by madvise logic.

Risks and study notes: many assertions vanish or degrade to compile-time-only validation outside debug configs. When reading call sites, always account for config-dependent diagnostics.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_evict.c`
Purpose and integration: address-space eviction engine for GGTT/PPGTT VMA placement. It is used when GTT reservations or inserts need space and may evict idle or active VMAs depending on flags.

Important symbols/config: `i915_gem_evict_something()` finds room for a new node using `drm_mm_scan`, LRU-ish `bound_list` traversal, optional GGTT flush/idle fallback, and eventual unbind of selected VMAs. `i915_gem_evict_for_node()` evicts anything overlapping a fixed target range with coloring awareness. `i915_gem_evict_vm()` attempts full VM eviction, with optional `busy_bo` reporting for WW retry flows. Helpers `grab_vma()`/`ungrab_vma()` stabilize objects during eviction.

Risks and study notes: eviction correctness depends on pins, activity state, cache-color guard pages, and global-vs-local VM differences. GGTT eviction may stall the GPU via `ggtt_flush()` because not all bindings are tracked uniformly through VMA activity. `PIN_NONBLOCK` significantly changes behavior; callers must expect `-ENOSPC` instead of waiting.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_evict.h`
Purpose and integration: prototypes for the three eviction entrypoints.

Important symbols/config: exports `i915_gem_evict_something()`, `i915_gem_evict_for_node()`, and `i915_gem_evict_vm()`.

Risks and study notes: the semantics are entirely in the `.c` file; the key study point is which caller uses full-search eviction versus fixed-range eviction.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_gtt.c`
Purpose and integration: lower-level GTT helpers for DMA mapping pages and reserving/inserting address-space nodes. It sits beneath VMA binding and eviction logic.

Important symbols/config: `i915_gem_gtt_prepare_pages()` maps SG tables for DMA and retries after shrinker pressure; `finish_pages()` unmaps with an optional idle-map workaround. `i915_gem_gtt_reserve()` tries to place a node at an exact offset, using `i915_gem_evict_for_node()` if necessary. `i915_gem_gtt_insert()` performs ranged placement with alignment, optional random victim selection, and finally full eviction via `i915_gem_evict_something()`.

Risks and study notes: many invariants are enforced with `GEM_BUG_ON()`: size/alignment/page bounds and “not aliasing PPGTT VM.” The random-offset first try is a performance heuristic for huge eviction lists, not a correctness requirement. Pin flags like `PIN_NOEVICT`, `PIN_NOSEARCH`, `PIN_MAPPABLE`, and `PIN_HIGH` are central to behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_gtt.h`
Purpose and integration: declarations and flag definitions for GTT page preparation and node placement.

Important symbols/config: `I915_COLOR_UNEVICTABLE` marks non-VMA nodes in `drm_mm`; exported functions are `prepare_pages`, `finish_pages`, `reserve`, and `insert`; pin/bind flags define search/eviction constraints plus bind scope (`PIN_GLOBAL`, `PIN_USER`) and fixed-offset handling.

Risks and study notes: these flags are reused broadly; understanding them is necessary to read GGTT pinning, VMA placement, and eviction behavior in the other files.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_ww.c`
Purpose and integration: wound-wait lock context utilities for multi-object GEM locking.

Important symbols/config: `i915_gem_ww_ctx_init()` initializes `ww_acquire_ctx`, object list, interruptibility, and `contended`; `i915_gem_ww_ctx_backoff()` unlocks all, slow-locks the contended reservation object, and re-adds it; `i915_gem_ww_unlock_single()` releases one locked object; `i915_gem_ww_ctx_fini()` unlocks all and finalizes the acquire context.

Risks and study notes: correctness depends on the discipline that locked objects are linked on `ww->obj_list` with held refs. `contended` ownership transfer is explicit: on failed slow-lock it drops the saved object ref itself. This is infrastructure used by GGTT pin and eviction paths.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_ww.h`
Purpose and integration: header for the wound-wait context type and helper macro.

Important symbols/config: defines `struct i915_gem_ww_ctx`; exports init/fini/backoff/unlock; `for_i915_gem_ww()` wraps the common retry loop, using internal `__i915_gem_ww_fini()` to convert `-EDEADLK` into a backoff/retry protocol.

Risks and study notes: the macro hides control flow; reading call sites is easier if you expand it mentally as “init, loop on deadlock, backoff, finally unlock.” `__i915_gem_ww_fini()` intentionally preserves `-EDEADLK` until retry is exhausted.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_getparam.c`
Purpose and integration: implements legacy/new `I915_GETPARAM` uAPI queries for userspace feature discovery.

Important symbols/config: the switch in `i915_getparam_ioctl()` returns PCI IDs/revision, fence counts, engine presence, LLC/WT/PPGTT/scheduler capabilities, secure batch support, command parser version, EU/subslice counts, reset capability, HuC/PXP/MMAP/perf/timestamp data, and many “always true” GEM/execbuf-era feature bits. Some params are rejected outright (`-ENODEV` for old UMS/DRI1 values, `-EINVAL` for unsupported topology params on newer platforms).

Risks and study notes: this file is uAPI surface, so behavior stability matters. Several values are capability- and privilege-dependent (`CAP_SYS_ADMIN`, GuC submission, engine presence). Comments explicitly note places where “always true” is an implementation shortcut that would need revisiting if hardware variance appears.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_getparam.h`
Purpose and integration: prototype header for the getparam ioctl handler.

Important symbols/config: exports `i915_getparam_ioctl(struct drm_device *, void *, struct drm_file *)`.

Risks and study notes: no local policy here; all compatibility behavior lives in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gmch.c`
Purpose and integration: legacy GMCH/MCHBAR setup helpers used during MMIO probe. It finds the host bridge, ensures the MCHBAR resource exists/enabled, and tears it down later if the driver enabled it.

Important symbols/config: `i915_gmch_bridge_setup()` locates bus 0 slot 0 bridge and registers a managed release action; `intel_alloc_mchbar_resource()` reads/writes PCI config space and allocates BAR space if firmware/PNP did not reserve it; `i915_gmch_bar_setup()` enables MCHBAR when needed except on VLV/CHV; `i915_gmch_bar_teardown()` disables/release-resources if the driver claimed them.

Risks and study notes: this is legacy chipset plumbing with direct PCI config mutations. `mchbar_need_disable` is the key ownership flag preventing the driver from undoing firmware-owned configuration. Resource behavior is platform-specific via `IS_I915G/GM`, `GRAPHICS_VER()`, and PNP reservation checks.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gmch.h`
Purpose and integration: declaration header for GMCH bridge/MCHBAR setup helpers.

Important symbols/config: exports bridge setup, BAR setup, and BAR teardown.

Risks and study notes: pair with `i915_driver_mmio_probe()`/`release()` to understand actual lifecycle use.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gpu_error.c`
Purpose and integration: GPU hang/error capture, serialization, export, and cleanup. It builds `i915_gpu_coredump` structures containing GT/engine registers, captured VMAs, GuC state, device/runtime metadata, params, and display snapshots, then exposes them via debugfs and sysfs.

Important symbols/config: formatting path uses `drm_i915_error_state_buf` and scatterlists via `err_print_to_sgl()`/`i915_gpu_coredump_copy_to_buffer()`. Capture path starts at `i915_capture_error_state()`, then `i915_gpu_coredump()` / `__i915_gpu_coredump()` / `intel_gt_coredump_alloc()` / `capture_engine()` and VMA compression helpers. `CONFIG_DRM_I915_COMPRESS_ERROR` switches between zlib compression and raw page copies. Export hooks are `i915_gpu_error_debugfs_register()` and `i915_gpu_error_sysfs_setup()`. Reset/disable control lives in `i915_reset_error_state()` and `i915_disable_error_state()`.

Risks and study notes: this is highly concurrent and memory-sensitive code, often running near reset/hang paths. It uses opportunistic allocation (`ALLOW_FAIL`, emergency pools), RCU/reference management, GT/engine-specific register snapshots, and configuration-dependent capture scope. Comments note a sysfs partial-read race if the stored dump changes between reads. For study, focus first on capture object graphs in `i915_gpu_error.h`, then on the three phases here: collect, serialize, expose.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gpu_error.h`
Purpose and integration: shared type and API definitions for GPU error capture and export.

Important symbols/config: defines all capture structs: `i915_vma_coredump`, `i915_request_coredump`, `intel_engine_coredump`, `intel_ctb_coredump`, `intel_gt_coredump`, `i915_gpu_coredump`, `i915_gpu_error`, and the serializer buffer. It also defines `CORE_DUMP_FLAG_IS_GUC_CAPTURE`, reset counters/helpers, reference helpers, and configuration-gated stubs when `CONFIG_DRM_I915_CAPTURE_ERROR` is disabled.

Risks and study notes: the shape of these structs explains most of the serializer output in `i915_gpu_error.c`. The header also shows which features disappear entirely behind config stubs, which is important when tracing call reachability.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gtt_view_types.h`
Purpose and integration: binary layout definitions for alternate GTT views used when a GEM object is mapped partially, rotated, or remapped.

Important symbols/config: packed structs `intel_remapped_plane_info`, `intel_rotation_info`, `intel_partial_info`, `intel_remapped_info`; enum `i915_gtt_view_type` uses the `sizeof()` of the payload structs as discriminants; `struct i915_gtt_view` stores the type plus union payload.

Risks and study notes: this is ABI/binary-layout sensitive. The use of `__packed` and the comment “Members need to contain no holes/padding” matter because view identity depends on exact layout/size. The enum values are not arbitrary integers; they encode payload size.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_hdcp_gsc.c`
Purpose and integration: display-side HDCP-over-GSC transport backend exposed through `i915_display_hdcp_interface`. It allocates a GGTT-pinned message buffer, formats GSC HECI headers, submits commands to media GT GSC firmware, and copies replies back to display HDCP callers.

Important symbols/config: `intel_hdcp_gsc_check_status()` validates that media GT GSC firmware is running; `intel_hdcp_gsc_initialize_message()` allocates a 2-page shmem object, maps it, pins a VMA, and splits it into input/output pages; `intel_gsc_send_sync()` wraps `intel_gsc_uc_heci_cmd_submit_packet()` and validates header markers/status/pending replies; `intel_hdcp_gsc_msg_send()` emits MTL headers, retries up to 20 times on `GSC_OUTFLAG_MSG_PENDING`, and copies reply payloads.

Risks and study notes: this path depends on `media_gt`, `intel_uc_uses_gsc_uc()`, and coherent GGTT access. It uses raw pointer arithmetic on mapped pages and assumes one-page maximum payloads minus header. Reply-size handling is permissive: it warns on mismatch but still copies `msg_out_len`. This is a boundary file between display HDCP logic and GT/GSC firmware plumbing.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_hdcp_gsc.h`
Purpose and integration: declaration header exporting the HDCP GSC interface instance.

Important symbols/config: `extern const struct intel_display_hdcp_interface i915_display_hdcp_interface;`.

Risks and study notes: implementation and all protocol details are in `i915_hdcp_gsc.c`; this header simply publishes the adapter.
