## `sources/bpf-next/drivers/dma-buf/sw_sync.c`
- Purpose: debugfs-backed software sync-timeline implementation for validation/testing of `dma_fence`/`sync_file`; key pieces are `sync_timeline_create()`, `sync_pt_create()`, `sync_timeline_signal()`, `timeline_fence_ops`, and ioctls `SW_SYNC_IOC_CREATE_FENCE`, `SW_SYNC_IOC_INC`, `SW_SYNC_GET_DEADLINE`.
- Dependencies/integration: builds on `sync_debug.h`, `sync_trace.h`, `sync_file_create()`, and generic fence APIs; `sw_sync_debugfs_fops` is exported for `sync_debug.c`. Risks/study notes: explicitly taints the kernel because user-created fences can deadlock drivers, deadline state is stored in a user flag bit, and same-seqno fence creation can reuse an existing fence object instead of allocating a new one.

## `sources/bpf-next/drivers/dma-buf/sync_debug.c`
- Purpose: global debug support for sync timelines plus debugfs setup under `/sys/kernel/debug/sync`; important symbols are `sync_timeline_debug_add/remove()`, `sync_info_debugfs_show()`, and `sync_debugfs_init()` via `late_initcall`.
- Dependencies/integration: consumes `struct sync_timeline` from `sync_debug.h` and publishes `info` plus `sw_sync` files, the latter wired to `sw_sync_debugfs_fops`. Risks/study notes: the timeline list is globally serialized by `sync_timeline_list_lock`, output is intentionally best-effort/debug-only, and the `"fences:"` section is just a header in this visible code.

## `sources/bpf-next/drivers/dma-buf/sync_debug.h`
- Purpose: shared internal header for the sw-sync/debug subsystem; defines `struct sync_timeline`, `struct sync_pt`, helper `dma_fence_parent()`, and the exported `sw_sync_debugfs_fops`.
- Dependencies/integration: ties together `dma_fence`, lists, rbtrees, spinlocks, `sync_file`, and UAPI `sync_file.h`; this is the ABI between `sw_sync.c`, `sync_debug.c`, and `sync_trace.h`. Risks/study notes: `dma_fence_parent()` depends on `extern_lock` pointing at `sync_timeline.lock`, and `value` is stored as `int` even though the design describes a 32-bit counter.

## `sources/bpf-next/drivers/dma-buf/sync_file.c`
- Purpose: anon-inode `sync_file` implementation that wraps a `dma_fence` as an fd; core paths are `sync_file_create()`, `sync_file_get_fence()`, `sync_file_get_name()`, `sync_file_merge()`, poll support, and ioctls `SYNC_IOC_MERGE`, `SYNC_IOC_FILE_INFO`, `SYNC_IOC_SET_DEADLINE`.
- Dependencies/integration: central userspace fence-fd bridge used by sw-sync and any `dma_fence` producer; relies on fence unwrap/merge helpers, RCU name access, and standard file/poll/ioctl infrastructure. Risks/study notes: file type validation is strict (`f_op` identity), poll callback registration is lazy, and `SYNC_IOC_FILE_INFO` has strict sizing/flag validation with a two-step “count then fetch” pattern.

## `sources/bpf-next/drivers/dma-buf/sync_trace.h`
- Purpose: tracepoint definition for `sync_timeline` state changes; only event here is `TRACE_EVENT(sync_timeline)` recording timeline name and value.
- Dependencies/integration: included with `CREATE_TRACE_POINTS` from `sw_sync.c`, and depends on `sync_debug.h` plus the tracepoint framework. Risks/study notes: standard multi-read trace-header pattern is used, and the trace surface is intentionally narrow: only timeline name/value, not per-fence details.

## `sources/bpf-next/drivers/dma-buf/udmabuf.c`
- Purpose: exports sealed memfd-backed pages as a `dma_buf` through misc device `udmabuf`; key paths are `udmabuf_create()`, `udmabuf_pin_folios()`, `export_udmabuf()`, DMA-buf ops for `mmap/vmap/map_dma_buf`, and ioctls `UDMABUF_CREATE`/`UDMABUF_CREATE_LIST`.
- Dependencies/integration: depends on memfd/shmem/hugetlb validation, folio pinning, scatter-gather mapping, DMA-buf reservation rules, and module params `list_limit` and `size_limit_mb`; it is a bridge from userspace memfd ranges to importable DMA memory. Risks/study notes: only shared mappings are allowed, page alignment and seals are mandatory, CPU access caches a mapped `sg_table`, and the visible code is sensitive to folio pin/unpin correctness and large-range resource pressure.

## `sources/bpf-next/drivers/dma/Kconfig`
- Purpose: top-level Kconfig for the DMA engine framework; defines `DMADEVICES`, debug toggles, core symbols like `DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`, `DMA_ACPI`, `DMA_OF`, many driver entries, and client options like `ASYNC_TX_DMA` and `DMATEST`.
- Dependencies/integration: this is the build-time control plane for the entire `drivers/dma` subtree and pulls in vendor sub-Kconfigs, including the AMD subtree in this work item. Risks/study notes: many drivers rely on `select`, so dependency propagation is nontrivial; `DMA_ENGINE_RAID` and some others are internal collector symbols rather than user-facing features.

## `sources/bpf-next/drivers/dma/Makefile`
- Purpose: object wiring for the DMA subsystem; notable configuration is `subdir-ccflags-$(CONFIG_DMADEVICES_DEBUG/VDEBUG)` and the `obj-*` mappings from Kconfig symbols to driver objects/subdirs.
- Dependencies/integration: mirrors `drivers/dma/Kconfig` and pulls in both core framework pieces and vendor trees such as `amd/`; also conditionally adds trace support for FSL eDMA. Risks/study notes: some subdirectories are entered unconditionally via `obj-y += ...` and rely on inner Makefiles for effective gating, so build reachability is broader than the visible top-level conditions suggest.

## `sources/bpf-next/drivers/dma/acpi-dma.c`
- Purpose: ACPI DMA helper layer that registers DMA controllers, parses CSRT for request-line metadata, and resolves `FixedDMA` resources into DMAengine channels; key APIs are `acpi_dma_controller_register/free()`, `acpi_dma_request_slave_chan_by_index/name()`, and `acpi_dma_simple_xlate()`.
- Dependencies/integration: ACPI-side analogue to OF DMA helpers, built around a global controller list protected by `acpi_dma_lock`; controller drivers plug in a translation callback and client drivers request channels by name or index. Risks/study notes: CSRT matching is based on MMIO base plus IRQ, `tx`/`rx` names fall back to indices 0/1, and “no request-line info” is encoded as both base/end being zero, which is a sentinel worth verifying against firmware expectations.

## `sources/bpf-next/drivers/dma/altera-msgdma.c`
- Purpose: DMAengine driver for Altera/Intel mSGDMA; it defines hardware descriptor/register layout, maintains software descriptor pools/lists, supports memcpy and slave-SG prep, and completes work through IRQ plus tasklet processing.
- Dependencies/integration: platform driver using named MMIO resources `csr`, `desc`, optional `resp`; registers one DMA device/channel and optionally an OF DMA controller. Risks/study notes: descriptor submission uses FIFO polling and busy waits, completion assumes in-order retirement from `active_list`, and response-less mode treats each IRQ as one completion, so ordering and hardware behavior are critical to correctness.

## `sources/bpf-next/drivers/dma/amba-pl08x.c`
- Purpose: large multi-variant AMBA DMAengine driver for PL080/PL081/PL080S/Nomadik/FTDMAC020; major pieces are virtual-vs-physical channel management, mux acquisition/release, LLI construction in `pl08x_fill_llis_for_desc()`, IRQ completion, and DT/platform probe logic.
- Dependencies/integration: built on AMBA, `virt-dma`, DMA pools, optional OF DMA translation, and optional debugfs; exposes memcpy plus slave/cyclic DMA depending on variant capability. Risks/study notes: this file is state-machine heavy and lock-sensitive, has several busy-wait hardware loops, hard limits transfers to `MAX_NUM_TSFR_LLIS`, and the visible `pl08x_free_virtual_channels()` only frees `chan` itself, so the separately allocated memcpy `chan->cd` and `chan->name` are worth auditing for leaks.

## `sources/bpf-next/drivers/dma/amd/Kconfig`
- Purpose: AMD-specific DMA driver selection; defines `AMD_AE4DMA`, `AMD_PTDMA`, and `AMD_QDMA` with their architecture/bus dependencies and framework selects.
- Dependencies/integration: pulled from `drivers/dma/Kconfig`; `AMD_AE4DMA` explicitly depends on `AMD_PTDMA`, confirming that AE4 reuses PTDMA common code rather than standing alone. Risks/study notes: AE4 and PTDMA both select `DMA_VIRTUAL_CHANNELS`, while QDMA also selects `REGMAP_MMIO`, hinting at a more register-abstraction-heavy implementation.

## `sources/bpf-next/drivers/dma/amd/Makefile`
- Purpose: AMD subtree build routing for `ae4dma/`, `ptdma/`, and `qdma/`.
- Dependencies/integration: direct Makefile counterpart to `amd/Kconfig`; each subdirectory encapsulates its own object composition and transport-specific pieces. Study notes: no extra logic lives here, so feature coupling is driven by Kconfig rather than Makefile conditionals.

## `sources/bpf-next/drivers/dma/amd/ae4dma/Makefile`
- Purpose: AE4DMA object composition; `ae4dma.o` is built from `ae4dma-dev.o` and conditionally `ae4dma-pci.o`.
- Dependencies/integration: shows AE4’s visible implementation split between generic core/queue code and PCI bootstrap. Risks/study notes: no non-PCI transport object is present in this subset, so practical deployment appears PCI-only.

## `sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma-dev.c`
- Purpose: AE4 core queue bring-up and completion handling; `ae4_core_init()` programs queue count, allocates coherent rings, requests per-queue IRQs, creates ordered workqueues, and then registers the shared PTDMA DMAengine/debugfs layer.
- Dependencies/integration: centered on `struct ae4_cmd_queue`/`pt_cmd_queue` from `ae4dma.h`, with per-queue delayed work in `ae4_pending_work()` and ISR `ae4_core_irq_handler()` feeding wakeups into the software completion loop. Risks/study notes: `max_hw_q` is module-configurable but not visibly capped against `MAX_AE4_HW_QUEUES`, the worker is an infinite wait loop living inside delayed work, and initialization of fields like `cmd_lock`, counters, and back-pointers is not visible here and should be verified elsewhere.

## `sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma-pci.c`
- Purpose: PCI transport layer for AE4DMA; probe enables the device, maps BARs, prefers MSI-X then falls back to MSI, sets DMA mask, tags `pt->ver = AE4_DMA_VERSION`, and invokes `ae4_core_init()`.
- Dependencies/integration: uses managed PCI helpers (`pcim_*`) and AE4 core state from `ae4dma.h`; removal only tears down work and IRQ-vector allocation because lower resources are managed. Risks/study notes: fallback MSI duplicates one IRQ across all queue slots, `dma_set_mask_and_coherent()` is called without checking its return value, and vector negotiation uses the full `MAX_AE4_HW_QUEUES` table width as the MSI-X target.

## `sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma.h`
- Purpose: shared AE4 register map, descriptor layout, queue/device structs, and exported hooks; key definitions include `MAX_AE4_HW_QUEUES`, `struct ae4_cmd_queue`, `struct ae4dma_desc`, and `AE4_DMA_VERSION`.
- Dependencies/integration: directly includes PTDMA common headers plus `virt-dma`, making the layering explicit: AE4 is a PTDMA-flavored engine with different MMIO/descriptor semantics. Risks/study notes: field naming for AE4 descriptor address halves is non-obvious, and the queue structure mixes hardware-ring state with Linux synchronization primitives, so ownership/lifetime needs careful tracking.

## `sources/bpf-next/drivers/dma/amd/ptdma/Makefile`
- Purpose: PTDMA object composition; common core is `ptdma-dev.o`, `ptdma-dmaengine.o`, `ptdma-debugfs.o`, with PCI front-end added under `CONFIG_PCI`.
- Dependencies/integration: this is the base shared code AE4 depends on through Kconfig and headers. Study notes: PTDMA’s split cleanly separates hardware control, DMAengine glue, debugfs, and bus transport.

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma-debugfs.c`
- Purpose: debugfs reporting for both PTDMA and AE4DMA; it emits device info, aggregate stats, and per-queue stats directories/files.
- Dependencies/integration: consumes `pt_device`, `pt_cmd_queue`, and AE4 queue wrappers; `ptdma_debugfs_setup()` is called after DMAengine registration by both PTDMA and AE4 paths. Risks/study notes: output is read-only operational telemetry, but it reads live MMIO/register-backed counters without locking, so snapshots can race active hardware.

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma-dev.c`
- Purpose: core PTDMA single-queue hardware driver; it initializes the command queue, formats passthrough descriptors, submits them to hardware, handles IRQ completion/error status, and tears everything down in `pt_core_destroy()`.
- Dependencies/integration: owns the low-level queue registers and interrupts, then hands off higher-level DMAengine exposure to `pt_dmaengine_register()` and debugfs setup. Risks/study notes: `pt_error_codes` is indexed directly by hardware error code with no visible bounds check, and `FIELD_PREP(DWORD0_IOC, desc->dw0)` in `pt_core_execute_cmd()` looks suspicious because it uses the whole word as the field value rather than a literal bit payload.

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma-dmaengine.c`
- Purpose: shared DMAengine adapter for PTDMA and AE4; it allocates virt-dma descriptors, formats passthrough memcpy work, chooses the proper command queue, starts descriptors, handles callbacks/completion, and registers/unregisters the DMA device.
- Dependencies/integration: bridges `ptdma.h` and `ae4dma.h` into one DMAengine surface keyed by `pt->ver`; AE4 uses per-queue virt channels while legacy PTDMA uses one. Risks/study notes: the AE4 path relies on command-list order matching hardware ring retirement, `ae4_core_queue_full()` mixes `MAX_CMD_QLEN` (100) with hardware `CMD_Q_LEN` (32), and AE4 address packing writes upper bits into `src_lo/dst_lo` and lower bits into `src_hi/dst_hi`, so descriptor field semantics are a prime audit target.

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma-pci.c`
- Purpose: PTDMA PCI probe/remove; allocates `pt_device`, maps BARs, acquires MSI-X or MSI, negotiates a 48-bit then 32-bit DMA mask, and invokes `pt_core_init()`.
- Dependencies/integration: hardware transport front-end for the PTDMA core, with BAR selection coming from `pt_dev_vdata` attached to PCI IDs. Risks/study notes: probe failure after IRQ enablement returns through a generic error path without an explicit visible `pt_free_irqs()` call, so partial-failure cleanup should be verified against managed-resource behavior.

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma.h`
- Purpose: shared PTDMA internal ABI; defines register offsets/bit masks, queue sizes, descriptor formats, device/queue/channel/command structures, and inline interrupt helpers.
- Dependencies/integration: central contract for PTDMA core, PCI, DMAengine glue, debugfs, and AE4 reuse; especially important symbols are `CMD_Q_LEN`, `SUPPORTED_INTERRUPTS`, `struct pt_cmd_queue`, `struct pt_device`, and `struct ptdma_desc`. Risks/study notes: bitfield descriptor members assume compiler layout/endian compatibility, and both `MAX_CMD_QLEN` and `CMD_Q_LEN` exist with different values, which matters because AE4-visible code uses both.

## `sources/bpf-next/drivers/dma/amd/qdma/Makefile`
- Purpose: QDMA object composition; `amd-qdma.o` is built from `qdma.o` plus `qdma-comm-regs.o`.
- Dependencies/integration: visible separation suggests `qdma-comm-regs.c` is a data table layer consumed by the main `qdma.o` logic. Study notes: no transport split is shown here, so bus glue likely lives inside unseen `qdma.o`.

## `sources/bpf-next/drivers/dma/amd/qdma/qdma-comm-regs.c`
- Purpose: default QDMA register-offset and bitfield tables; `qdma_regos_default[]` maps logical register IDs to offsets/counts, and `qdma_regfs_default[]` maps logical field IDs to bit ranges.
- Dependencies/integration: pure data layer depending on enums/macros from `qdma.h`; likely used by generic register access helpers in unseen QDMA code to avoid hardcoding offsets. Risks/study notes: several fields span large logical bit positions (for packed context records rather than single MMIO words), and the `.c` file’s internal include guard is unusual, suggesting it may be intended for textual reuse as well as normal compilation.
