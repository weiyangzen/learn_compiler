## `sources/bpf-next/drivers/gpu/drm/xe/xe_hwmon.c`
- Purpose: implements the Xe hwmon frontend for discrete GPUs, exposing temperatures, power limits, energy, voltage, current limits, and fan RPM through the Linux hwmon/sysfs API.
- Key symbols: `struct xe_hwmon` caches scale shifts, boot power limits, energy/fan history, and thermal metadata; `xe_hwmon_get_reg()` is the central platform/channel register mapper; `xe_hwmon_*_is_visible/read/write()` form the hwmon ops surface; `xe_hwmon_get_preregistration_info()` preloads units, boot limits, energy baselines, fan baselines, and thermal mailbox state.
- Dependencies/configuration: heavy use of `xe_mmio`, `xe_pcode`, PM runtime guards, platform IDs (`XE_BATTLEMAGE`, `XE_DG2`, `XE_PVC`), mailbox capability flags such as `has_mbx_power_limits`, and Intel PMT telemetry for Battlemage energy reads.
- Integration role: registered by `xe_hwmon_register()` only on dGFX PF/non-VF devices; combines mailbox-backed and MMIO-backed implementations behind one hwmon device, and also installs custom sysfs attributes for power interval knobs.
- Risks/study notes: code is highly platform- and capability-conditional; power writes intentionally clamp both to hardware encoding limits and boot firmware defaults; energy handling relies on software accumulation to survive 32-bit counter wrap; `is_vram_ch_available()` mutates label state during visibility checks; visibility often depends on live register values, so sysfs surface can vary by firmware state.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hwmon.h`
- Purpose: public declaration for hwmon registration.
- Key symbols: `xe_hwmon_register(struct xe_device *xe)`.
- Dependencies/configuration: compiled only when `CONFIG_HWMON` is reachable; otherwise provided as a no-op inline stub.
- Integration role: lets core Xe bring up hwmon without scattering `#ifdef CONFIG_HWMON`.
- Risks/study notes: this header is intentionally thin; all behavior lives in `xe_hwmon.c`.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_i2c.c`
- Purpose: probes/registers the Xe MMIO-backed DesignWare I2C host adapter and the attached management-controller client device(s).
- Key symbols: `xe_i2c_read_endpoint()` reads the endpoint descriptor from MMIO; `xe_i2c_register_adapter()` creates a `platform_device` with software-node properties; `xe_i2c_notifier()` watches `i2c_bus_type` for the adapter to appear; `xe_i2c_irq_handler/reset/postinstall()` bridge Xe interrupts into the I2C adapter IRQ.
- Dependencies/configuration: depends on PCI, platform bus, software fwnodes, regmap callbacks over Xe MMIO, optional endpoint IRQ capability bit `XE_I2C_EP_CAP_IRQ`, survivability-mode gating, and SR-IOV PF-only availability.
- Integration role: `xe_i2c_probe()` is the entry point from the Xe device; it powers up the hidden controller, registers bus notifier + adapter + optional IRQ domain, then asynchronously creates the `"amc"` I2C client once the adapter device exists.
- Risks/study notes: client creation is async and ordered via notifier/workqueue rather than direct probe; only `client[0]` is instantiated even though the endpoint format supports up to 3 addresses; interrupt forwarding relies on deassert/reassert of config bits; suspend/resume paths directly poke PCI config shadow registers in MMIO.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_i2c.h`
- Purpose: public API and types for Xe I2C support.
- Key symbols: `struct xe_i2c_endpoint`, `struct xe_i2c`, `XE_I2C_EP_COOKIE_DEVICE`, `XE_I2C_EP_CAP_IRQ`, and probe/IRQ/PM helpers.
- Dependencies/configuration: real API is enabled under `CONFIG_I2C`; otherwise all entry points become inert stubs.
- Integration role: stores adapter/client/notifier/IRQ-domain state under `xe->i2c`.
- Risks/study notes: endpoint format is tiny and firmware-defined, so most logic assumes the MMIO cookie and capability bits are trustworthy.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_irq.c`
- Purpose: central interrupt setup, reset, dispatch, suspend/resume, and MSI/MSI-X plumbing for the Xe driver.
- Key symbols: top-level handlers `xelp_irq_handler()`, `dg1_irq_handler()`, and `vf_mem_irq_handler()`; engine interrupt programming in `xe_irq_enable_hwe()`; reset/postinstall flows in `xe_irq_reset()` and `xe_irq_postinstall()`; MSI-X vector management through the `xe_irq_msix_*` helpers.
- Dependencies/configuration: ties together GT engine IRQ routing, display IRQs, hw-error IRQs, GuC/GSC/PXP, I2C, MERT, SR-IOV VF memirq mode, PCI IRQ vector APIs, and per-platform MMIO register layouts.
- Integration role: selects the correct interrupt model for bare metal vs VF and MSI vs MSI-X; owns the global `xe->irq.enabled` gate and is the place where cross-subsystem interrupt side effects are sequenced.
- Risks/study notes: many version/platform branches (`GRAPHICS_VERx100`, memirq, MSI-X, VF/PF) make this easy to regress; DG1 path includes a DPC containment all-ones MMIO guard; engine identity decode is spin-wait based; MSI-X uses an `xarray` allocator for both fixed and dynamic vectors, so lifetime bugs would be global.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_irq.h`
- Purpose: public interrupt-management API for the Xe driver.
- Key symbols: `XE_IRQ_DEFAULT_MSIX`, `xe_irq_init/install/suspend/resume()`, `xe_irq_enable_hwe()`, and public MSI-X request/free helpers.
- Dependencies/configuration: exports `irq_handler_t`-based interfaces to other Xe subsystems.
- Integration role: establishes the narrow contract other modules use instead of reaching into `xe->irq` internals.
- Risks/study notes: MSI-X helper exposure means other subsystems can allocate vectors, so call ordering with global install/free matters.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_late_bind_fw.c`
- Purpose: loads “late bind” firmware blobs via an MEI component after the Xe device is up, currently with explicit fan-control firmware support.
- Key symbols: `parse_lb_layout()` and `parse_cpd_header()` validate nested firmware container formats and extract manifest version; `__xe_late_bind_fw_init()` selects/request firmware blobs; `xe_late_bind_work()` pushes payloads through `intel_lb_component_ops`; `xe_late_bind_init()` wires the MEI component and ordered workqueue.
- Dependencies/configuration: depends on component framework, firmware loader, Intel late-bind MEI interfaces, pcode fan-count query, PM runtime, and `CONFIG_INTEL_MEI_LB` plus `CONFIG_INTEL_MEI_GSC`.
- Integration role: `xe_late_bind` acts as a deferred firmware side channel outside the normal GuC/GSC firmware path; initialization can queue work before the MEI component binds, then retries payload submission on `-EBUSY`.
- Risks/study notes: firmware layout parsing is strict and hard-fails on malformed headers; worker waits up to 20s for component binding, then permanently drops the payload on failure; payloads are copied into drmm-managed memory and nulled to prevent reattempts after fatal errors.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_late_bind_fw.h`
- Purpose: public API for late-bind firmware initialization, reload, and worker draining.
- Key symbols: `xe_late_bind_init()`, `xe_late_bind_fw_load()`, `xe_late_bind_wait_for_worker_completion()`.
- Dependencies/configuration: operates on `struct xe_late_bind`.
- Integration role: lets core device lifecycle code trigger initial load and synchronize teardown/resume.
- Risks/study notes: semantics are stateful because `xe_late_bind_fw_load()` only queues already-initialized payloads.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_late_bind_fw_types.h`
- Purpose: defines the persistent state for late-bind firmware and its MEI component connection.
- Key symbols: `enum xe_late_bind_fw_id`, `struct xe_late_bind_fw`, `struct xe_late_bind_component`, `struct xe_late_bind`, `XE_LB_MAX_PAYLOAD_SIZE`.
- Dependencies/configuration: uses `gsc_version` from `xe_uc_fw_abi.h`, ordered workqueues, and Intel late-bind component ops.
- Integration role: embedded in `struct xe_device` and indexed by firmware ID.
- Risks/study notes: payload ownership is manual despite drmm allocation; `disable` is the only visible guard for PM-resume reload suppression.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt.c`
- Purpose: PF-side manager for Local Memory Translation Tables used to virtualize VRAM access for SR-IOV VFs.
- Key symbols: `xe_lmtt_init()` selects 2-level vs multi-level ops and allocates the root directory; `xe_lmtt_init_hw()` programs LMEM config registers; `xe_lmtt_prepare_pages()/populate_pages()/drop_pages()` manage per-VF table trees; `xe_lmtt_invalidate_hw()` coordinates GT and MERT TLB invalidation.
- Dependencies/configuration: requires `CONFIG_PCI_IOV`, PF mode, pinned VRAM BOs, `xe_map` writes into page tables, platform-specific `lmtt_ops`, GuC TLB invalidation, and optional root-tile MERT invalidation.
- Integration role: bridges software-managed per-VF page tables with hardware LMEM directory pointers after reset and after VF mapping updates.
- Risks/study notes: allocation is recursive and error unwinding in `__lmtt_alloc_range()` / `lmtt_alloc_range()` does not visibly free partially created child tables, so partial-tree leaks are a code path worth auditing; page table memory is required to live in VRAM and uses encoded physical offsets, so alignment assumptions are critical.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt.h`
- Purpose: public PF-only LMTT API.
- Key symbols: init, HW init/invalidate, per-VF prepare/populate/drop, PT size estimate, and page-size query.
- Dependencies/configuration: real implementation appears only with `CONFIG_PCI_IOV`; otherwise only minimal no-op stubs are provided.
- Integration role: exposes the LMTT control surface without leaking internals.
- Risks/study notes: no stubs are provided here for all helpers, only for basic init/HW init, so callers are expected to be compiled conditionally.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_2l.c`
- Purpose: defines the two-level LMTT layout and encoding rules for older platforms.
- Key symbols: `lmtt_2l_*` helpers and exported `lmtt_2l_ops`; `LMTT_2L_HAW` is 35 or 37 bits depending on `CONFIG_DRM_XE_LMTT_2L_128GB`.
- Dependencies/configuration: compile-time sizing uses `BUILD_BUG_ON`, `ilog2`, alignment macros, and bitfield encoders.
- Integration role: provides the `xe_lmtt_ops` implementation chosen by `xe_lmtt_init()` on pre-1260 hardware.
- Risks/study notes: the whole format assumes 2 MiB leaf pages and 64 KiB directory alignment; any register/spec drift would break address encoding globally.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_ml.c`
- Purpose: defines the multi-level LMTT format for newer hardware with 48-bit host/guest LMEM addressing.
- Key symbols: `lmtt_ml_*` helpers and exported `lmtt_ml_ops`; introduces a root L3, per-VF L2, and 2 MiB leaf PTEs.
- Dependencies/configuration: similar bitfield/alignment machinery to the 2-level variant, but with 64-bit PDEs and a 32 GiB second-level stride.
- Integration role: selected by `xe_lmtt_init()` when `GRAPHICS_VERx100(xe) >= 1260`.
- Risks/study notes: all upper-level entries are 64-bit while leaves are 32-bit, so mixed-width table walking is a key detail when reading or extending the code.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_types.h`
- Purpose: shared internal types for LMTT implementations.
- Key symbols: `struct xe_lmtt`, `struct xe_lmtt_pt`, `struct xe_lmtt_ops`, `LMTT_PTE_INVALID`.
- Dependencies/configuration: abstracts page-table-tree shape from the hardware-format-specific ops tables.
- Integration role: this is the contract between generic `xe_lmtt.c` logic and the per-format files.
- Risks/study notes: `entries[]` only exists for non-leaf tables, so generic code must keep level accounting correct.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lrc.c`
- Purpose: builds, initializes, updates, dumps, and snapshots Xe logical ring contexts, including ring state, HW context image, PPHWSP, workarounds, seqno fencing, and timestamp/utilization tracking.
- Key symbols: `struct xe_lrc` layout helpers; platform-specific encoded register tables consumed by `set_offsets()`; `xe_lrc_create()/destroy()`; `xe_lrc_ctx_init()` for full context image setup; `setup_wa_bb()` and `setup_indirect_ctx()` for workaround/restore batches; `xe_lrc_timestamp()` and snapshot/dump helpers for debug and accounting.
- Dependencies/configuration: depends on BO/GGTT mapping, VM page-table descriptors, engine register layouts, MI/GFX instructions, workarounds from `xe_wa*`, memirq/MSI-X, configfs test hooks, and platform/version gates across Gen12/DG2/MTL/Xe2.
- Integration role: this is the core execution-context constructor used by exec queues and hang-replay/debug infrastructure; it also embeds memory-based interrupt pointers and per-context workaround state into the hardware image.
- Risks/study notes: a large amount of behavior is encoded as register/index constants and raw batch dwords; configfs-provided restore batches intentionally taint the kernel; timestamp logic uses `CONTEXT_ACTIVE` as a sentinel and rereads state to reduce races; buffer-size assumptions for WA/indirect BO setup are enforced only at runtime.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lrc.h`
- Purpose: public API for LRC creation, ring manipulation, register access, timestamping, snapshots, and seqno fence wiring.
- Key symbols: `struct xe_lrc_snapshot`, creation flags like `XE_LRC_CREATE_RUNALONE` and `XE_LRC_CREATE_USER_CTX`, ring helpers, seqno/timestamp helpers, and `xe_lrc_setup_wa_bb_with_scratch()`.
- Dependencies/configuration: exposes `struct xe_lrc` from `xe_lrc_types.h` and ties into DRM printer, exec queue, VM, and fence APIs.
- Integration role: concentrates nearly all non-internal LRC operations used by submission and debug code.
- Risks/study notes: header exposes a broad surface area, so callers can mutate HW-context state directly through register/ring helpers.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lrc_types.h`
- Purpose: defines the persistent LRC object stored by submission code.
- Key symbols: `struct xe_lrc`, flags `XE_LRC_FLAG_INDIRECT_CTX` and `XE_LRC_FLAG_INDIRECT_RING_STATE`, embedded `xe_hw_fence_ctx`, and cached `ctx_timestamp`.
- Dependencies/configuration: couples BO ownership, ring state, descriptor encoding, and fence sequencing into one object.
- Integration role: internal storage backing the public API in `xe_lrc.h`.
- Risks/study notes: `ring.old_tail` is present in the type but not used in the visible code here, suggesting coordination with other submission paths outside this subset.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_macros.h`
- Purpose: tiny macro utility header for warning/debug patterns.
- Key symbols: `XE_WARN_ON` aliases `WARN_ON`; `XE_IOCTL_DBG()` logs ioctl argument-check failures with file/line metadata.
- Dependencies/configuration: expects `drm_dbg()` visibility from the including unit.
- Integration role: standardizes low-cost debug assertions across Xe code.
- Risks/study notes: `XE_IOCTL_DBG()` evaluates the condition once and returns it, so callers can both log and branch on the same expression.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_map.h`
- Purpose: wraps `iosys_map` memory access with Xe-specific memory-access assertions.
- Key symbols: `xe_map_memcpy_to/from`, `xe_map_memset`, `xe_map_read32`, `xe_map_write32`, and typed `xe_map_rd/wr` helpers.
- Dependencies/configuration: every helper calls `xe_device_assert_mem_access(xe)` before touching shared memory, covering sysmem and VRAM mappings.
- Integration role: provides a common “safe” access layer for BO-backed structures like LRCs and LMTTs, especially where dGFX runtime power state matters.
- Risks/study notes: direct `xe_map_write32()` uses a plain store for non-I/O memory; correctness depends on surrounding code handling any needed ordering/visibility.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mem_pool.c`
- Purpose: implements a DRM-MM-backed suballocator over a GGTT-pinned BO, with optional shadow BO support for atomic-style command/data replacement.
- Key symbols: internal `struct xe_mem_pool` holds `drm_mm`, active/shadow BOs, swap mutex, and CPU pointer; `xe_mem_pool_init()` creates the pool; `xe_mem_pool_sync()/sync_shadow_locked()/swap_shadow_locked()` manage shadow updates; node helpers wrap `drm_mm`.
- Dependencies/configuration: uses managed BO creation, `xe_map` for sync to/from I/O memory mappings, `drm_mm`, and optional `XE_MEM_POOL_BO_FLAG_INIT_SHADOW_COPY`.
- Integration role: gives higher-level Xe code a reusable allocator for GPU-visible subranges while abstracting whether the underlying BO is normal CPU memory or I/O memory.
- Risks/study notes: allocator operations have no internal lock, so callers must serialize insertion/removal themselves; I/O-memory pools rely on a separate CPU shadow buffer plus explicit flush/readback helpers; shadow swapping only protects BO replacement, not general node mutation.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mem_pool.h`
- Purpose: public API for memory-pool creation, shadow synchronization, node allocation, and debug dumping.
- Key symbols: `xe_mem_pool_init`, `xe_mem_pool_gpu_addr`, `xe_mem_pool_bo_swap_guard`, node insert/free/address helpers.
- Dependencies/configuration: depends on `drm_mm`, `struct mutex`, and `xe_mem_pool_types.h`.
- Integration role: hides the internal pool structure while allowing clients to use suballocation and shadow-swap features.
- Risks/study notes: API shape makes caller-side locking obligations important; that is not encoded in types.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mem_pool_types.h`
- Purpose: defines the externally visible node type and pool init flag.
- Key symbols: `XE_MEM_POOL_BO_FLAG_INIT_SHADOW_COPY`, `struct xe_mem_pool_node`.
- Dependencies/configuration: node is just a `drm_mm_node` wrapper.
- Integration role: keeps the public API opaque while still allowing clients to hold allocation handles.
- Risks/study notes: because the node is thin, almost all semantics live in the allocator functions rather than the type.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_memirq.c`
- Purpose: implements memory-based interrupt reporting, where engines/GuC write interrupt source/status bytes into memory instead of relying solely on MMIO status registers.
- Key symbols: `xe_memirq_init()` allocates and initializes the report pages; `xe_memirq_source_ptr()/status_ptr()/enable_ptr()` hand GGTT addresses to LRC/GuC setup; `xe_memirq_init_guc()` programs GuC self-config KLVs; `xe_memirq_handler()` and `xe_memirq_hwe_handler()` dispatch byte-vector interrupts.
- Dependencies/configuration: active only when `xe_device_uses_memirq(xe)`; depends on UC system BO allocation, GuC self-config, engine IRQ offsets, and MSI-X rules that duplicate report pages per engine instance.
- Integration role: this is the IRQ backend for scalable VF / high-fanout engine interrupt delivery and is consumed both by LRC setup and top-level IRQ handling.
- Risks/study notes: visible `memirq->enabled` state is only written in reset/postinstall here and not checked during dispatch, so higher-level IRQ gating is assumed; the protocol expects bytes to become `0xff`, with any other nonzero value treated as suspicious but still consumed.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_memirq.h`
- Purpose: public API for memory-based interrupt initialization, GuC setup, pointer export, and dispatch.
- Key symbols: pointer getters, reset/postinstall hooks, engine/global handlers, and `xe_memirq_guc_sw_int_0_irq_pending()`.
- Dependencies/configuration: used by IRQ setup, LRC programming, and GuC code.
- Integration role: provides the narrow API around the memory-backed interrupt page layout.
- Risks/study notes: header assumes callers already know whether memirq mode is active.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_memirq_types.h`
- Purpose: defines the memory layout and storage object for memirq pages.
- Key symbols: `XE_MEMIRQ_STATUS_OFFSET(inst)`, `XE_MEMIRQ_SOURCE_OFFSET(inst)`, `XE_MEMIRQ_ENABLE_OFFSET`, and `struct xe_memirq`.
- Dependencies/configuration: layout is intentionally packed into a single page per instance, with fixed status/source/mask offsets.
- Integration role: shared by allocator/setup/dispatch code.
- Risks/study notes: comments map the offsets to ISR/IIR/IMR semantics, which is the key mental model when reading handler code.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mert.c`
- Purpose: handles MERT initialization, LMTT invalidation completion, and MERT-generated interrupt processing.
- Key symbols: `xe_mert_init_early()` initializes the spinlock/completion state; `xe_mert_invalidate_lmtt()` triggers a hardware invalidate and waits; `mert_handle_cat_error()` decodes category errors; `xe_mert_irq_handler()` completes invalidation waits and processes CAT errors.
- Dependencies/configuration: root-tile only, depends on MERT MMIO registers, Xe wedging, and SR-IOV logging helpers.
- Integration role: supplements GT-side LMTT invalidation on platforms with standalone MERT hardware and surfaces catastrophic address-translation faults.
- Risks/study notes: timeout is fixed at `HZ/4`; unexpected CAT error codes wedge the device; invalidation state is edge-triggered by `tlb_inv_triggered`, so missed IRQs would stall callers until timeout.

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mert.h`
- Purpose: public MERT API and state type.
- Key symbols: `struct xe_mert`, `xe_mert_init_early()`, `xe_mert_invalidate_lmtt()`, `xe_mert_irq_handler()`.
- Dependencies/configuration: only meaningful under `CONFIG_PCI_IOV`; non-IOV builds get only an empty IRQ-handler stub here.
- Integration role: lets LMTT/IRQ code interact with MERT without exposing MMIO details.
- Risks/study notes: only the IRQ handler is stubbed in the non-IOV branch in this header excerpt, so other callers are expected to be compiled out elsewhere.
