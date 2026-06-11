## `sources/bpf-next/include/linux/interrupt.h`
- Purpose: central IRQ/softirq/tasklet public header. It defines interrupt trigger/behavior flags, `struct irqaction`, affinity descriptors, softirq IDs, tasklet APIs, probing helpers, and thin wrappers around core IRQ allocation/enabling interfaces.
- Important symbols/config: `IRQF_*` flag space controls sharing, threading, suspend behavior, percpu delivery, and timer semantics; `request_irq()`/`devm_request_irq()` force `IRQF_COND_ONESHOT`; `struct irq_affinity{,_desc,_notify}` model SMP affinity policy; `force_irqthreads()` is config/static-key driven; `NR_SOFTIRQS`, `softirq_action`, tasklet state bits, and `SOFTIRQ_HOTPLUG_SAFE_MASK` expose deferred-execution plumbing.
- Dependencies/integration/risks/study notes: pulls in IRQ core, cpumask, workqueue, jump-label, arch IRQ/ptrace headers and exposes many extern hooks implemented elsewhere. Heavy `#ifdef CONFIG_SMP`, `CONFIG_PREEMPT_RT`, `CONFIG_LOCKDEP`, `CONFIG_IRQ_FORCED_THREADING`, `CONFIG_PROC_FS`, `CONFIG_GENERIC_IRQ_PROBE` gating means semantics vary materially by build. Study the inline helpers that silently degrade to `-EINVAL`/no-op on !SMP or !feature builds, and the deprecated tasklet API comments.

## `sources/bpf-next/include/linux/interval_tree.h`
- Purpose: generic interval-tree node/API declaration on top of cached rbtrees, plus a span iterator that alternates between covered and uncovered ranges.
- Important symbols/config: `struct interval_tree_node` stores `start`, inclusive `last`, and augmented `__subtree_last`; core APIs are `interval_tree_insert/remove`, `interval_tree_iter_first/next`, and `interval_tree_subtree_search`; `struct interval_tree_span_iter` exposes hole/used spans with `is_hole` tri-state.
- Dependencies/integration/risks/study notes: depends only on `linux/rbtree.h` here, with implementation elsewhere. Inclusive interval endpoints are easy to misuse, especially when mixing with half-open ranges. Span iteration is greedy and returns coverage classification rather than nodes, so consumers must not assume per-node granularity.

## `sources/bpf-next/include/linux/interval_tree_generic.h`
- Purpose: macro template for generating type-specific augmented interval-tree implementations.
- Important symbols/config: `INTERVAL_TREE_DEFINE(...)` emits insert/remove/search/iteration functions and uses `RB_DECLARE_CALLBACKS_MAX` for subtree augmentation. The macro contract requires caller-supplied accessors/field names for node type, rb link, endpoint type, start/last accessors, and subtree-max field.
- Dependencies/integration/risks/study notes: depends on `linux/rbtree_augmented.h`; integration is compile-time code generation for subsystems needing custom interval types. Risks are mostly macro misuse: wrong inclusive-end semantics, incorrect `ITSUBTREE` field, or inconsistent `ITSTART/ITLAST` ordering will silently break search invariants. Good study target for understanding leftmost-match and O(1) root fast-path rejection.

## `sources/bpf-next/include/linux/io-64-nonatomic-hi-lo.h`
- Purpose: fallback 64-bit MMIO accessors for hardware/register layouts that require high-32 then low-32 ordering.
- Important symbols/config: `hi_lo_readq{,_relaxed}` and `hi_lo_writeq{,_relaxed}` split 64-bit values across two 32-bit accesses; `ioread64_hi_lo`, `iowrite64_hi_lo`, and big-endian variants do the same for iomap-style APIs; `readq`/`writeq` and `ioread64`/`iowrite64` are conditionally aliased if not already provided.
- Dependencies/integration/risks/study notes: depends on `linux/io.h` and integer types. Integration point is architecture/device code lacking native atomic 64-bit MMIO. Main risk is choosing the wrong ordering/header for a device register pair; another is assuming atomicity or snapshot consistency when the hardware can change between the two 32-bit operations.

## `sources/bpf-next/include/linux/io-64-nonatomic-lo-hi.h`
- Purpose: same fallback space as the previous header, but for devices requiring low-32 then high-32 ordering.
- Important symbols/config: `lo_hi_readq{,_relaxed}`, `lo_hi_writeq{,_relaxed}`, iomap-style `ioread64_lo_hi`/`iowrite64_lo_hi`, and big-endian variants; conditional macro exports for `readq`, `writeq`, `ioread64`, `iowrite64`, etc.
- Dependencies/integration/risks/study notes: same dependency pattern as the hi-lo header. The critical integration detail is register ordering: using `lo_hi_*` vs `hi_lo_*` is a device ABI decision. The `_is_nonatomic` markers advertise that callers must tolerate torn reads/writes at the hardware level.

## `sources/bpf-next/include/linux/io-mapping.h`
- Purpose: page-granular abstraction for temporarily or permanently mapping device memory, especially useful on constrained virtual-address systems.
- Important symbols/config: `struct io_mapping { base, size, prot, iomem }`; under `CONFIG_HAVE_ATOMIC_IOMAP`, `io_mapping_map_atomic_wc()`/`_local_wc()` use fixmap/local mapping primitives with preempt/pagefault suppression; fallback build permanently `ioremap_wc()`s the whole range and the atomic/local APIs become wrappers around that.
- Dependencies/integration/risks/study notes: depends on low-level iomap/page helpers plus `linux/io.h`; integration role is driver-side mapping of WC device apertures. Risks are offset bounds (`BUG_ON`), PREEMPT_RT differences (`migrate_disable()` vs `preempt_disable()`), and the fact that “atomic” APIs change behavior substantially between configs even though the interface stays the same.

## `sources/bpf-next/include/linux/io-pgtable.h`
- Purpose: public IOMMU page-table abstraction layer between IOMMU drivers and backend page-table format implementations.
- Important symbols/config: `enum io_pgtable_fmt` enumerates supported formats; `struct io_pgtable_cfg` captures quirks, page-size bitmap, address sizes, TLB callbacks, optional custom alloc/free hooks, and format-private config unions; `struct io_pgtable_ops` exposes `map_pages`, `unmap_pages`, `iova_to_phys`, optional walk and dirty-tracking; `struct io_pgtable_init_fns` advertises per-format alloc/free/caps.
- Dependencies/integration/risks/study notes: depends on `linux/iommu.h`; it is the glue between generic IOMMU code and format backends like ARM LPAE/v7s/Mali/Apple DART. Risks are quirk-heavy behavior (`IO_PGTABLE_QUIRK_*`), backend-specific support for custom allocators, and strict expectations around nonblocking TLB callbacks. Study the distinction between external `io_pgtable_ops` and internal `struct io_pgtable`.

## `sources/bpf-next/include/linux/io.h`
- Purpose: common high-level I/O remap/memremap declarations and managed-resource wrappers over arch `asm/io.h`.
- Important symbols/config: copy helpers `__ioread32_copy`, `__iowrite32_copy`, `__iowrite64_copy`; `devm_ioremap*`, `devm_memremap`, `pci_remap_cfgspace`; WC/memtype helpers `arch_phys_wc_add`, `arch_io_reserve_memtype_wc`; `MEMREMAP_*` flags and `range_is_allowed()` under `CONFIG_STRICT_DEVMEM`.
- Dependencies/integration/risks/study notes: integrates architecture I/O primitives with device-managed lifetimes and MMU/no-MMU differences. Several APIs are feature-gated (`CONFIG_MMU`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_PCI`, `CONFIG_STRICT_DEVMEM`), often degrading to `NULL`/no-op. Study the comments around non-posted PCI config mappings and memory-type tracking; those indicate subtle ordering/caching requirements.

## `sources/bpf-next/include/linux/io_uring.h`
- Purpose: small integration header exposing io_uring task-lifecycle hooks to the rest of the kernel.
- Important symbols/config: under `CONFIG_IO_URING`, declares cancel/free/fork helpers, opcode-to-string lookup, and `io_is_uring_fops()`. Inline wrappers only call heavy helpers when `current->io_uring`, `tsk->io_uring`, or `tsk->io_uring_restrict` are set.
- Dependencies/integration/risks/study notes: depends on `task_struct` fields and file/xarray types. Integration role is process/file lifecycle cleanup in generic kernel paths. On !`CONFIG_IO_URING`, everything compiles to inert stubs, so callers must not depend on side effects when the feature is disabled.

## `sources/bpf-next/include/linux/io_uring/cmd.h`
- Purpose: kernel-side API for `IORING_OP_URING_CMD` style driver commands.
- Important symbols/config: `struct io_uring_cmd` carries the file, SQE pointer, opcode/flags, and a 32-byte inline `pdu`; `IORING_URING_CMD_CANCELABLE` and `_REISSUE` reserve top SQE flag bits for kernel use; `io_uring_sqe_cmd()`/`_sqe128_cmd()` and `io_uring_cmd_to_pdu()` enforce size/layout at compile time; completion/import helpers are declared under `CONFIG_IO_URING`.
- Dependencies/integration/risks/study notes: depends on UAPI SQE layout, internal io_uring types, and blk-mq/request interfaces. Integration role is driver extensibility with async completion, deferred task_work execution, fixed-buffer import, and multishot CQEs. Risks: callers must propagate core-provided `issue_flags` instead of inventing values, respect pdu size limits, and handle !`CONFIG_IO_URING` returning `-EOPNOTSUPP`.

## `sources/bpf-next/include/linux/io_uring/net.h`
- Purpose: narrow declaration point for socket-related `uring_cmd` handling.
- Important symbols/config: single API `io_uring_cmd_sock(struct io_uring_cmd *cmd, unsigned int issue_flags)` with a !`CONFIG_IO_URING` stub returning `-EOPNOTSUPP`.
- Dependencies/integration/risks/study notes: intentionally minimal; it decouples networking users from deeper io_uring internals. Study value is mostly in seeing how subsystems offer opt-in integration with compile-time stubs.

## `sources/bpf-next/include/linux/io_uring_types.h`
- Purpose: core internal type/flag definitions for io_uring context, requests, rings, resource tables, task_work, and command plumbing.
- Important symbols/config: `enum io_uring_cmd_flags`, `REQ_F_*` bit space, `struct io_uring_task`, `struct io_rings`, `struct io_ring_ctx`, and `struct io_kiocb` are the major state carriers. Helpers `io_kiocb_to_cmd()`/`cmd_to_io_kiocb()` overlay opcode-specific private data on a fixed request object.
- Dependencies/integration/risks/study notes: depends on block, task_work, bitmap, llist, and UAPI ring definitions. Integration role is layout contract between io_uring core and feature modules like networking, poll, provided buffers, io-wq, BPF filters, and multishot completions. Risks are high: many fields are lock/context sensitive, flags mix user-visible bits with internal bits, and the large unions rely on strict struct layout discipline.

## `sources/bpf-next/include/linux/ioam6.h`
- Purpose: thin kernel wrapper for IPv6 IOAM UAPI definitions.
- Important symbols/config: only includes `<uapi/linux/ioam6.h>`.
- Dependencies/integration/risks/study notes: integration is ABI exposure without extra kernel-side helpers. Study value is minimal here; semantics live in the UAPI header or implementation files, not this wrapper.

## `sources/bpf-next/include/linux/ioam6_genl.h`
- Purpose: thin wrapper for IPv6 IOAM generic-netlink UAPI.
- Important symbols/config: only includes `<uapi/linux/ioam6_genl.h>`.
- Dependencies/integration/risks/study notes: same pattern as `ioam6.h`; this header mainly establishes the kernel-side include path for the UAPI contract.

## `sources/bpf-next/include/linux/ioam6_iptunnel.h`
- Purpose: thin wrapper for IPv6 IOAM lightweight-tunnel UAPI.
- Important symbols/config: only includes `<uapi/linux/ioam6_iptunnel.h>`.
- Dependencies/integration/risks/study notes: again just ABI surfacing. Any substantive behavior must be studied elsewhere.

## `sources/bpf-next/include/linux/iocontext.h`
- Purpose: block-layer per-task I/O context and per-queue association definitions for elevator/accounting use.
- Important symbols/config: `struct io_cq` links an `io_context` to a `request_queue`; `ICQ_EXITED`/`ICQ_DESTROYED` flag bits track teardown; `struct io_context` holds refcounts, `ioprio`, and under `CONFIG_BLK_ICQ` an ICQ radix tree/list plus release work. `copy_io()` fast-paths to 0 when no current `io_context`.
- Dependencies/integration/risks/study notes: depends on radix tree, RCU, workqueue, and block configuration. Integration role is scheduler/elevator metadata storage keyed by task+queue. The long comment documents subtle locking/RCU lifetime rules; that is the main study target and the main risk area.

## `sources/bpf-next/include/linux/iomap.h`
- Purpose: core filesystem iomap interface for extent mapping, buffered I/O, direct I/O, writeback, fiemap/seek, and folio-based read/write helpers.
- Important symbols/config: mapping types `IOMAP_HOLE`..`IOMAP_INLINE`; mapping flags `IOMAP_F_*`; operation flags `IOMAP_WRITE`, `IOMAP_DIRECT`, `IOMAP_DAX`, `IOMAP_ATOMIC`, etc.; `struct iomap`, `struct iomap_ops`, `struct iomap_iter`, `struct iomap_write_ops`, `struct iomap_read_ops`, `struct iomap_dio_ops`, `struct iomap_ioend`.
- Dependencies/integration/risks/study notes: integrates filesystems with block/DAX/writeback/direct-I/O engines. Many helpers encode nontrivial semantics: inclusive vs trimmed lengths, anonymous-write sectors, source-vs-destination maps for reflink/COW, and completion ordering via `iomap_ioend`. Risks come from flag combinations, stale cached maps, and the contract that successful submit/build paths must later call the corresponding finish/completion helpers.

## `sources/bpf-next/include/linux/iommu-debug-pagealloc.h`
- Purpose: optional debug-pagealloc sanitizer hook for IOMMU mappings.
- Important symbols/config: under `CONFIG_IOMMU_DEBUG_PAGEALLOC`, declares static key `iommu_debug_initialized`, page extension ops `page_iommu_debug_ops`, and wrapper `iommu_debug_check_unmapped()` that conditionally calls `__iommu_debug_check_unmapped()`.
- Dependencies/integration/risks/study notes: integration is lightweight: callers can always invoke `iommu_debug_check_unmapped()`, and it becomes free/no-op when disabled. The static key keeps runtime overhead low once compiled in.

## `sources/bpf-next/include/linux/iommu-dma.h`
- Purpose: declarations for DMA-API implementations that route mappings through an IOMMU.
- Important symbols/config: `use_dma_iommu(dev)` keys off `dev->dma_iommu` under `CONFIG_IOMMU_DMA`; the rest are map/unmap/alloc/sync helpers for phys, SG, contiguous and noncontiguous buffers, mmap, sgtable export, and merge-boundary queries.
- Dependencies/integration/risks/study notes: integrates device DMA ops with IOMMU-backed address translation. This header exposes the surface area but not policy; callers must still match map/unmap and sync direction/attrs correctly. !`CONFIG_IOMMU_DMA` only stubs the boolean helper, not the function declarations.

## `sources/bpf-next/include/linux/iommu-helper.h`
- Purpose: small helper utilities for IOMMU aperture math and bitmap allocation.
- Important symbols/config: `iommu_device_max_index()`, `iommu_is_span_boundary()`, `iommu_num_pages()`, plus extern `iommu_area_alloc()`.
- Dependencies/integration/risks/study notes: depends on generic math/log2 helpers. The most important risk is boundary/alignment reasoning: `iommu_is_span_boundary()` requires power-of-two `boundary_size` and `iommu_num_pages()` assumes page-size alignment math based on `io_page_size`.

## `sources/bpf-next/include/linux/iommu.h`
- Purpose: primary kernel IOMMU API and type system, covering domains, device ops, fault handling, dirty tracking, groups, SVA/PASID, reserved regions, attach flows, and many config-sensitive stubs.
- Important symbols/config: permission flags `IOMMU_READ/WRITE/CACHE/NOEXEC/MMIO/PRIV`; `struct iommu_domain`, `iommu_ops`, `iommu_domain_ops`, `iommu_device`, `iommu_fault_param`, `iommu_iotlb_gather`, `iommu_dirty_bitmap`, `iommu_fwspec`, `iommu_sva`; domain types `IOMMU_DOMAIN_*`; helpers for TLB gather/dirty recording and large user-copy helpers for iommufd driver data.
- Dependencies/integration/risks/study notes: this is the nexus for generic DMA, page-table backends, IOPF, iommufd, MSI remapping, and SVA. Risks are mostly semantic complexity: many operations are optional; feature behavior changes drastically under `CONFIG_IOMMU_API`, `CONFIG_IOMMU_MM_DATA`, `CONFIG_IOMMU_IOPF`, `CONFIG_IOMMU_DMA`, etc.; and several helpers reset state (`iommu_iotlb_sync()` reinitializes the gather). Good study targets are the separation between core ops vs domain ops, and the explicit lifetime/ownership comments.

## `sources/bpf-next/include/linux/iommufd.h`
- Purpose: in-kernel interface for the `iommufd` subsystem, including object model, device binding, access objects, vIOMMU/vDEVICE/HW queue abstractions, and driver-core helper APIs.
- Important symbols/config: `enum iommufd_object_type`; base `struct iommufd_object`; device attach/replace/detach APIs; `struct iommufd_access_ops`; `struct iommufd_viommu`, `iommufd_vdevice`, `iommufd_hw_queue`, and `iommufd_viommu_ops`; config-gated core entry points for ctx lookup, page pin/RW, VFIO compat, object dependencies, and mmap registration; `VIOMMU_STRUCT_SIZE`/`VDEVICE_STRUCT_SIZE`/`HW_QUEUE_STRUCT_SIZE` layout guards.
- Dependencies/integration/risks/study notes: tightly integrated with `iommu.h` and UAPI `linux/iommufd.h`. Main risks are object lifetime/dependency management and strict layout contracts for driver-extended objects. Many helpers return `-EOPNOTSUPP` when `CONFIG_IOMMUFD` or `CONFIG_IOMMUFD_DRIVER_CORE` is off, so drivers must branch cleanly.

## `sources/bpf-next/include/linux/iopoll.h`
- Purpose: polling macros for MMIO or arbitrary condition checking with timeout, in sleepable and atomic variants.
- Important symbols/config: `poll_timeout_us` and `poll_timeout_us_atomic` are the generic engines; `read_poll_timeout*` and typed wrappers `readl_poll_timeout`, `readq_relaxed_poll_timeout_atomic`, etc. specialize them for register accessors.
- Dependencies/integration/risks/study notes: depends on timekeeping/delay/io primitives. Integration role is driver wait loops around hardware state changes. Risks: the macros reevaluate `op`/`cond`; sleepable variants cannot run in atomic context; atomic variants intentionally approximate wall-clock time and may underestimate it.

## `sources/bpf-next/include/linux/ioport.h`
- Purpose: kernel resource-tree definitions and APIs for I/O ports, memory ranges, IRQ/DMA resources, and reservation/allocation helpers.
- Important symbols/config: `struct resource`; extensive `IORESOURCE_*` flag space and descriptor enums; convenience initializers `DEFINE_RES*`; resource math helpers (`resource_size`, `resource_contains`, `resource_overlaps`, `resource_union/intersection`); global roots `ioport_resource`, `iomem_resource`, `soft_reserve_resource`; request/release/devm walk APIs.
- Dependencies/integration/risks/study notes: this header underpins PCI/platform resource management, ioremap sanity, hotplug/memblock-style walking, and exclusive resource enforcement. Risks center on flag correctness (`IORESOURCE_UNSET`, type bits, exclusivity) and inclusive `start/end` ranges. The comments note ABI exposure of some flags via sysfs, so bit positions are stable interface.

## `sources/bpf-next/include/linux/ioprio.h`
- Purpose: helpers for Linux I/O priority classes and mapping scheduler state to default I/O priority.
- Important symbols/config: `IOPRIO_DEFAULT`, `ioprio_valid()`, `task_nice_ioprio()`, `task_nice_ioclass()`, `__get_task_ioprio()`, `get_current_ioprio()`, and `set_task_ioprio()`.
- Dependencies/integration/risks/study notes: depends on scheduler APIs, RT helpers, `iocontext.h`, and UAPI `linux/ioprio.h`. Under `CONFIG_BLOCK`, `__get_task_ioprio()` reads `task->io_context` and asserts locking for non-current tasks; otherwise it returns default. Study the fallback behavior when no explicit ioprio is set.

## `sources/bpf-next/include/linux/ioremap.h`
- Purpose: helper to recognize whether an address lies in the kernel ioremap region.
- Important symbols/config: `is_ioremap_addr()` strips KASAN tags and checks against `IOREMAP_START`/`IOREMAP_END`, defaulting to the vmalloc range when generic ioremap/IO memory is enabled.
- Dependencies/integration/risks/study notes: depends on KASAN, pgtable, and vmalloc arch constants. Integration value is mostly diagnostic/safety logic. Risk is architecture variance: comments explicitly say ioremap does not always use generic vmalloc space, so arches may override the bounds.

## `sources/bpf-next/include/linux/iosys-map.h`
- Purpose: abstraction over pointers that may reference normal system memory or MMIO, allowing one code path for both.
- Important symbols/config: `struct iosys_map { union ptr; bool is_iomem; }`; initializers and setters for system vs I/O memory; helpers for null/equality/clear/increment; copy/set primitives `iosys_map_memcpy_to/from`, `iosys_map_memset`; typed read/write macros `iosys_map_rd/wr` and field-access helpers.
- Dependencies/integration/risks/study notes: depends on `linux/io.h` and string ops. Integration role is especially useful in DRM/graphics-like buffer code that may back onto VRAM/MMIO or RAM. Risks: open-coding field access is discouraged, 64-bit I/O reads degrade to memcpy on !`CONFIG_64BIT`, and unaligned typed access can still be problematic despite the abstraction.

## `sources/bpf-next/include/linux/iov_iter.h`
- Purpose: inline iteration engine over `struct iov_iter` storage variants.
- Important symbols/config: per-backend handlers `iterate_ubuf`, `iterate_iovec`, `iterate_kvec`, `iterate_bvec`, `iterate_folioq`, `iterate_xarray`, `iterate_discard`; generic frontends `iterate_and_advance2`, `iterate_and_advance`, and `iterate_and_advance_kernel`; callback types `iov_step_f` and `iov_ustep_f`.
- Dependencies/integration/risks/study notes: depends on `uio`, `bvec`, and folio queue abstractions. Integration role is generic buffered/direct I/O plumbing that needs to walk heterogeneous iterator backends while updating offsets/counts consistently. Risks: callbacks return “remaining bytes”, not consumed bytes; UBUF/IOVEC paths may fault; kernel-only helper explicitly excludes user-backed iterators.

## `sources/bpf-next/include/linux/iova.h`
- Purpose: IOVA allocator types and helpers for DMA/IOMMU address management.
- Important symbols/config: `struct iova` stores PFN range; `struct iova_domain` manages the rb-tree, cached nodes, granule, start PFN, 32-bit limits, and per-CPU rcaches; helpers convert between PFNs, DMA addresses, offsets, and alignment (`iova_shift`, `iova_mask`, `iova_align`, `iova_dma_addr`, `iova_pfn`).
- Dependencies/integration/risks/study notes: depends on rbtrees and DMA mapping types. Under `CONFIG_IOMMU_IOVA`, allocation/free/cache APIs are available; otherwise most helpers stub to NULL/0/no-op. The important study point is that all sizing/alignment is in units of the domain granule, so bugs usually come from mixing byte sizes and PFN counts incorrectly.
