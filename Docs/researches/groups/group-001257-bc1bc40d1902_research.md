## `sources/bpf-next/drivers/dibs/Kconfig`
- Purpose: declares the DIBS core driver and optional loopback device support.
- Key symbols/config: `CONFIG_DIBS` builds the `dibs` class/module; `CONFIG_DIBS_LO` enables a software-emulated `lo` DIBS device for same-OS testing.
- Dependencies/integration: `DIBS_LO` depends on `DIBS`; help text explicitly positions DIBS as an abstraction layer for DIBS devices and clients such as SMC.
- Risks/study notes: default is off for both options, so nothing in `drivers/dibs/` is reachable unless selected; loopback is test-oriented and not described as hardware-faithful.

## `sources/bpf-next/drivers/dibs/Makefile`
- Purpose: wires the DIBS objects into Kbuild.
- Key symbols/config: `dibs_main.o` is always part of `dibs.o`; `dibs_loopback.o` is appended only when `CONFIG_DIBS_LO=y`.
- Dependencies/integration: `obj-$(CONFIG_DIBS) += dibs.o` makes the whole class conditional on the Kconfig symbol.
- Risks/study notes: build structure shows loopback is not standalone; it extends the core class module.

## `sources/bpf-next/drivers/dibs/dibs_loopback.c`
- Purpose: implements a software loopback DIBS device that allocates local buffers, exposes DIBS ops, and simulates data movement/interrupt delivery.
- Key symbols/config: global `lo_dev`; `dibs_lo_ops`; `DIBS_LO_SUPPORT_NOCOPY`; `DIBS_LO_MAX_DMBS`; hash table of `dibs_lo_dmb_node` keyed by random `token`; `dmb_clientid_arr` ties DMB slots to client IDs.
- Dependencies/integration: depends on `dibs_dev_alloc/add/del`, `struct dibs_dev_ops`, UUID helpers, folio allocation, kernel hash tables, and client callback `subs[client_id]->ops->handle_irq()`. `dibs_loopback_init/exit()` are called by `dibs_main.c`.
- Risks/study notes: token uniqueness is handled by retry under write lock; DMB lifetime uses `refcount_t` plus hash lookup under `rwlock_t`. `move_data()` copies under the hash read lock, then optionally synthesizes an IRQ mask with `ror16(0x1000, idx)`. Study the unregister/attach/detach paths closely: there is a deliberate race-handling branch where attach can fail if unregistration has decremented refcount to zero but hash removal has not finished yet.

## `sources/bpf-next/drivers/dibs/dibs_loopback.h`
- Purpose: declares loopback-only structures and init/exit hooks, with stubs when loopback is disabled.
- Key symbols/config: `DIBS_LO_DMBS_HASH_BITS`, `DIBS_LO_MAX_DMBS`, `struct dibs_lo_dmb_node`, `struct dibs_lo_dev`.
- Dependencies/integration: includes `linux/dibs.h`, hashtable, waitqueue, and bitmap support; `#if IS_ENABLED(CONFIG_DIBS_LO)` keeps callers buildable regardless of config.
- Risks/study notes: the header encodes core scaling limits for the loopback device (`5000` DMBs, 12-bit hash); these limits drive allocation sizes and slot bitmap width in the `.c` file.

## `sources/bpf-next/drivers/dibs/dibs_main.c`
- Purpose: implements the DIBS class core: client registration, device registration, sysfs exposure, and module/class lifetime.
- Key symbols/config: `dibs_class`, global `clients[MAX_DIBS_CLIENTS]`, `max_client`, `dibs_dev_list`, exported APIs `dibs_register_client`, `dibs_unregister_client`, `dibs_dev_alloc`, `dibs_dev_add`, `dibs_dev_del`.
- Dependencies/integration: integrates `struct dibs_client` with every registered `struct dibs_dev`; creates sysfs attributes `gid` and `fabric_id`; calls `dibs_loopback_init/exit()` during init/exit.
- Risks/study notes: locking is split between `dibs_dev_list.mutex`, `clients_lock`, and per-device `spinlock_t`. `dibs_unregister_client()` refuses removal if any device slot in `dmb_clientid_arr` is still owned by that client. `dibs_dev_alloc()` only initializes the device shell; `dibs_dev_add()` allocates the client-ID array and attaches existing clients. Study the add/remove ordering because client callbacks run while global lists are being updated.

## `sources/bpf-next/drivers/dio/Makefile`
- Purpose: defines the DIO bus object files.
- Key symbols/config: unconditionally builds `dio.o`, `dio-driver.o`, and `dio-sysfs.o` into this directory’s object set.
- Dependencies/integration: indicates the bus core, driver-model glue, and sysfs attributes are split into separate compilation units.
- Risks/study notes: no visible Kconfig gating here; enablement comes from parent build logic not shown in this prompt.

## `sources/bpf-next/drivers/dio/dio-driver.c`
- Purpose: provides DIO bus/driver-model glue: match, probe, register, unregister, and bus registration.
- Key symbols/config: `dio_match_device()`, `dio_device_probe()`, `dio_bus_match()`, `dio_register_driver()`, `dio_unregister_driver()`, `dio_bus_type`.
- Dependencies/integration: depends on `struct dio_dev`, `struct dio_driver`, `dio_bus_type`, and ID helpers like `DIO_WILDCARD` and `DIO_NEEDSSECID`. Uses generic driver core `driver_register()`/`driver_unregister()`.
- Risks/study notes: matching is asymmetric for IDs needing secondary IDs versus low-byte-only IDs. Probe binds only if `d->driver` is still unset and normalizes nonnegative driver `probe()` returns to success.

## `sources/bpf-next/drivers/dio/dio-sysfs.c`
- Purpose: creates per-device sysfs files exposing DIO identification and resource information.
- Key symbols/config: attributes `id`, `ipl`, `secid`, `name`, `resource`; helper `dio_create_sysfs_dev_files()`.
- Dependencies/integration: depends on `struct dio_dev` accessors/macros like `dio_resource_start/end/flags`.
- Risks/study notes: uses legacy `DEVICE_ATTR(..., S_IRUGO, ...)` and `sprintf()` patterns rather than newer `sysfs_emit()`. Error handling is first-failure only; there is no visible rollback of already-created files on partial failure.

## `sources/bpf-next/drivers/dio/dio.c`
- Purpose: implements DIO bus discovery on HP300, board naming, resource registration, device instantiation, and a pre-scan `dio_find()` helper.
- Key symbols/config: global `struct dio_bus dio_bus`; optional `CONFIG_DIO_CONSTANTS` name table; `dio_find()`, `dio_init()`, `dio_scodetophysaddr()`.
- Dependencies/integration: depends heavily on `linux/dio.h` macros for ID extraction, address calculation, bus holes, board size, and IPL. Registers the bus device, reserves I/O memory resources, then registers each discovered `dio_dev`.
- Risks/study notes: scanning mixes direct virtual addressing for DIO and `ioremap()` for DIO-II. Device names and sysfs files are created per select code. Early-fault-safe probing uses `copy_from_kernel_nofault()` before reading ID bytes. Study the lifetime around `device_register()` and `put_device()`; failures after discovery continue scanning rather than aborting the whole bus.

## `sources/bpf-next/drivers/dma-buf/Kconfig`
- Purpose: defines DMA-BUF framework feature toggles, test options, sync-file support, heaps, and `udmabuf`.
- Key symbols/config: `SYNC_FILE`, `SW_SYNC`, `UDMABUF`, `DMABUF_DEBUG`, `DMABUF_SELFTESTS`, `DMABUF_HEAPS`.
- Dependencies/integration: most options depend on `DMA_SHARED_BUFFER`; `SW_SYNC` additionally needs `DEBUG_FS`; `UDMABUF` needs `MEMFD_CREATE` or `COMPILE_TEST` and `MMU`. Heap suboptions are delegated to `drivers/dma-buf/heaps/Kconfig`.
- Risks/study notes: `DMABUF_DEBUG` defaults on under `DEBUG` and materially changes SG-table wrapping behavior in core code.

## `sources/bpf-next/drivers/dma-buf/Makefile`
- Purpose: defines the DMA-BUF core, optional heap/sync drivers, and selftest objects.
- Key symbols/config: always builds `dma-buf.o`, `dma-fence*.o`, `dma-resv.o`, `dma-buf-mapping.o`; conditionally builds `dma-heap.o`, `heaps/`, `sync_file.o`, `sw_sync.o`, `udmabuf.o`, and `dmabuf_selftests.o`.
- Dependencies/integration: shows fence, reservation, and mapping helpers are core framework pieces; selftests aggregate `selftest.o` plus per-area tests.
- Risks/study notes: `dmabuf_selftests-y` names the exact test translation units covered by `CONFIG_DMABUF_SELFTESTS`.

## `sources/bpf-next/drivers/dma-buf/dma-buf-mapping.c`
- Purpose: provides exporter-side helpers for turning MMIO physical vectors into DMA-mapped SG tables and tearing them down.
- Key symbols/config: `fill_sg_entry()`, `calc_sg_nents()`, private `struct dma_buf_dma`, exported `dma_buf_phys_vec_to_sgt()` and `dma_buf_free_sgt()`.
- Dependencies/integration: depends on `dma_resv_assert_held()`, P2P DMA routing (`pci_p2pdma_map_type`, `pci_p2pdma_bus_addr_map`), IOVA helpers, `dma_map_phys()`, and SG-table APIs.
- Risks/study notes: this intentionally builds SG tables with no CPU page linkage (`sg_set_page(..., NULL, 0, 0)`) and sets `orig_nents = 0` so importers can detect “DMA-only” tables. Error unwinding differs across bus-address, IOVA, and host-mapped paths; understanding which path sets `dma->state` is central.

## `sources/bpf-next/drivers/dma-buf/dma-buf.c`
- Purpose: implements the main DMA-BUF object model: anon-file creation, global tracking, attach/detach, mapping, CPU access, poll/ioctl behavior, vmap, debugfs, and sync-file import/export.
- Key symbols/config: global `dmabuf_list`, `dma_buf_export()`, `dma_buf_fd/get/put()`, attach/map/unmap helpers, `dma_buf_ioctl()`, `dma_buf_poll()`, SG wrapping helpers, `dma_buf_invalidate_mappings()`, `dma_buf_begin/end_cpu_access()`, `dma_buf_vmap/vunmap()`.
- Dependencies/integration: integrates VFS, pseudo-fs mount `dmabuf`, `dma_resv`, `dma_fence`, `sync_file`, importer/exporter callback tables, debugfs, and tracepoints.
- Risks/study notes: lock discipline is explicit and critical; many APIs require the reservation lock held while others must be called unlocked. `CONFIG_DMABUF_DEBUG` wraps SG tables to hide `struct page`. Notable visible mismatch: the `dma_buf_set_name()` comment mentions `-EBUSY` when attached, but the implementation simply replaces the name under spinlock. Another visible oddity is attachment waits: static importers wait on `DMA_RESV_USAGE_KERNEL` inside `dma_buf_map_attachment()`, while dynamic importers are expected to synchronize externally.

## `sources/bpf-next/drivers/dma-buf/dma-fence-array.c`
- Purpose: implements a fence container that represents “all” or “any” semantics over multiple underlying fences.
- Key symbols/config: `struct dma_fence_array`, `dma_fence_array_ops`, `dma_fence_array_alloc/init/create()`, `dma_fence_match_context()`, iteration helpers `dma_fence_array_first/next()`.
- Dependencies/integration: depends on core fence callbacks, `irq_work`, and lockdep class rebinding to avoid false recursive-lock reports.
- Risks/study notes: pending error propagation uses sentinel `PENDING_ERROR`; signaling completion is deferred through `irq_work` so callback context stays safe. The init path explicitly warns if callers try to nest fence containers instead of flattening them.

## `sources/bpf-next/drivers/dma-buf/dma-fence-chain.c`
- Purpose: implements an ordered chain of fences/timeline nodes with garbage collection of completed predecessors.
- Key symbols/config: `dma_fence_chain_walk()`, `dma_fence_chain_find_seqno()`, `dma_fence_chain_ops`, `dma_fence_chain_init()`.
- Dependencies/integration: uses RCU to traverse and replace `prev` links, `irq_work` to rearm signaling, and fence-context/seqno ordering rules.
- Risks/study notes: chain walking may free/compress completed prefix nodes on the fly. `dma_fence_chain_init()` reuses prior context only when sequence ordering is monotonic; otherwise it allocates a new context. The implementation explicitly forbids putting a chain container inside the contained `fence` field.

## `sources/bpf-next/drivers/dma-buf/dma-fence-unwrap.c`
- Purpose: flattens fence containers (`dma_fence_chain`, `dma_fence_array`) into simple iteration and merge helpers.
- Key symbols/config: `dma_fence_unwrap_first/next()`, `dma_fence_dedup_array()`, `__dma_fence_unwrap_merge()`, `fence_cmp()`.
- Dependencies/integration: depends on chain/array helpers and kernel `sort()`.
- Risks/study notes: merge first scans for unsignaled fences and latest signaled timestamp, then fast-paths zero/one unsignaled fence and otherwise deduplicates by context while keeping the latest seqno. Ownership is subtle: duplicate fences are `dma_fence_put()` during dedup, and merge may return one of the existing fences directly.

## `sources/bpf-next/drivers/dma-buf/dma-fence.c`
- Purpose: implements the core DMA fence primitive: initialization, signaling, callbacks, waiting, lockdep signaling annotations, stub fences, and status/name helpers.
- Key symbols/config: global `dma_fence_stub`, `dma_fence_context_alloc()`, `dma_fence_signal*()`, `dma_fence_wait_timeout()`, `dma_fence_add/remove_callback()`, `dma_fence_default_wait()`, `dma_fence_set_deadline()`, `dma_fence_driver_name()`, `dma_fence_timeline_name()`.
- Dependencies/integration: integrates lockdep, RCU, tracepoints, wait scheduling, kref lifetime, and driver-provided `dma_fence_ops`.
- Risks/study notes: fence completion can legally detach ops after signaling if no custom release/wait exists. The lockdep annotations model cross-thread wait-vs-signal dependencies. Visible issue: `dma_fence_timeline_name()` returns `ops->get_driver_name(fence)` rather than `ops->get_timeline_name(fence)`, which looks like a likely bug in the shown code.

## `sources/bpf-next/drivers/dma-buf/dma-heap.c`
- Purpose: implements the generic DMA-heap userspace allocation framework and `/dev/dma_heap/*` char-device plumbing.
- Key symbols/config: `struct dma_heap`, global `heap_list`, `dma_heap_buffer_alloc()`, `dma_heap_ioctl()`, exported `dma_heap_get_drvdata()`, `dma_heap_get_name()`, `dma_heap_add()`.
- Dependencies/integration: depends on DMA-BUF export/fd APIs, char devices, XArray minor allocation, uAPI `DMA_HEAP_IOCTL_ALLOC`, and per-heap `dma_heap_ops.allocate()`.
- Risks/study notes: ioctl handling is size-flexible and zero-fills structure expansion gaps for ABI compatibility. Heap names are checked for uniqueness only after `device_create()`, so duplicate registration does some work before rollback. `mem_accounting` is a module parameter consumed by specific heap implementations.

## `sources/bpf-next/drivers/dma-buf/dma-resv.c`
- Purpose: implements reservation objects that hold RCU-protected sets of fences with usage classes, plus iteration/copy/wait/query utilities.
- Key symbols/config: `struct dma_resv_list`, `dma_resv_init/fini()`, `dma_resv_reserve_fences()`, `dma_resv_add_fence()`, iterator families, `dma_resv_get_fences()`, `dma_resv_get_singleton()`, `dma_resv_wait_timeout()`, `dma_resv_describe()`.
- Dependencies/integration: tightly coupled to `dma_fence`, `ww_mutex` locking, RCU publication of fence tables, and lockdep priming for MM/shrinker/MMU-notifier interactions.
- Risks/study notes: active unsignaled fences live at the front of the table; signaled fences are pushed to the back during reserve/grow. Writers must reserve space before add. Unlocked iteration can restart if the list changes, and callers are expected to observe `dma_resv_iter_is_restarted()`.

## `sources/bpf-next/drivers/dma-buf/heaps/Kconfig`
- Purpose: declares concrete DMA-heap backends.
- Key symbols/config: `DMABUF_HEAPS_SYSTEM` for buddy-backed heap and `DMABUF_HEAPS_CMA` for CMA-backed heap.
- Dependencies/integration: both depend on `DMABUF_HEAPS`; CMA heap also depends on `DMA_CMA`.
- Risks/study notes: help text frames system heap as the default safe choice and CMA heap as topology-dependent contiguous memory.

## `sources/bpf-next/drivers/dma-buf/heaps/Makefile`
- Purpose: builds concrete heap backends under the heap framework.
- Key symbols/config: `system_heap.o` under `CONFIG_DMABUF_HEAPS_SYSTEM`; `cma_heap.o` under `CONFIG_DMABUF_HEAPS_CMA`.
- Dependencies/integration: matches the Kconfig split exactly.
- Risks/study notes: no common helper object here; each heap fully implements its own exporter ops.

## `sources/bpf-next/drivers/dma-buf/heaps/cma_heap.c`
- Purpose: implements a DMA-BUF exporter backed by CMA-allocated physically contiguous pages.
- Key symbols/config: `struct cma_heap`, `struct cma_heap_buffer`, per-attachment `struct dma_heap_attachment`, exporter ops `cma_heap_buf_ops`, allocator `cma_heap_allocate()`, heap registration helpers `__add_cma_heap()` and `add_cma_heaps()`.
- Dependencies/integration: depends on CMA APIs, DMA-BUF exporter callbacks, SG-table mapping, `vm_fault` insertion, and generic DMA-heap registration.
- Risks/study notes: allocation zeroes pages manually and aborts on fatal signals during highmem clearing. Attachments prebuild SG tables from the backing page array. CPU access hooks sync mapped attachments and vmap cache. The map path converts any `dma_map_sgtable()` failure to `-ENOMEM`, losing the original errno from the DMA API.

## `sources/bpf-next/drivers/dma-buf/heaps/system_heap.c`
- Purpose: implements a general-purpose DMA-BUF exporter backed by pages from the buddy allocator, with optional confidential-computing shared-memory mode.
- Key symbols/config: `struct system_heap_buffer`, `struct system_heap_priv`, allocation orders `{8,4,0}`, `system_heap_allocate()`, `system_heap_buf_ops`, heap registration in `system_heap_create()`.
- Dependencies/integration: depends on DMA-BUF, DMA mapping, SG tables, `vmap`, page encryption helpers, and the generic DMA-heap framework.
- Risks/study notes: allocation uses large-page-first fallback for IOMMU efficiency and optionally sets `__GFP_ACCOUNT` based on `mem_accounting`. `system_cc_shared` decrypts pages before export and intentionally leaks pages that cannot be re-encrypted on release. Visible asymmetry: map uses `DMA_ATTR_CC_SHARED` when needed, but unmap always passes `0`, which is worth auditing.

## `sources/bpf-next/drivers/dma-buf/selftest.c`
- Purpose: provides the common selftest harness and module parameters for DMA-BUF selftests.
- Key symbols/config: generated `selftests[]` table from `selftests.h`, module params per test plus `st_filter`, `run_selftests()`, `__subtests()`, `apply_subtest_filter()`.
- Dependencies/integration: all concrete selftest translation units register through `selftests.h`; module init runs enabled tests in declaration order.
- Risks/study notes: if no individual test is enabled, all default to enabled. Filtering supports `caller/name` and negation syntax. Positive return values and `-ENOTTY` are treated as invalid selftest conventions.

## `sources/bpf-next/drivers/dma-buf/selftest.h`
- Purpose: declares the selftest entry points and the subtest helper interface.
- Key symbols/config: generated function prototypes from `selftests.h`, `struct subtest`, `subtests()` macro, `SUBTEST(x)`.
- Dependencies/integration: used by each `st-*` file and by the harness.
- Risks/study notes: the macro-driven registration means test naming in `selftests.h` is ABI-like for module parameters and logging.

## `sources/bpf-next/drivers/dma-buf/selftests.h`
- Purpose: central manifest of top-level DMA-BUF selftests.
- Key symbols/config: `sanitycheck`, `dma_fence`, `dma_fence_chain`, `dma_fence_unwrap`, `dma_resv`.
- Dependencies/integration: consumed multiple times with different macro definitions to generate enums, prototypes, test tables, and module parameters.
- Risks/study notes: order matters; comments state execution is in listed order and `sanitycheck` must remain first.

## `sources/bpf-next/drivers/dma-buf/st-dma-fence-chain.c`
- Purpose: stress-tests `dma_fence_chain` behavior: seqno lookup, out-of-order completion, signaling propagation, waiting, and racing lookup/signaling.
- Key symbols/config: mock fence cache `slab_fences`, helpers `mock_fence()`, `mock_chain()`, `fence_chains_init/fini()`, top-level `dma_fence_chain()`.
- Dependencies/integration: depends on core fence/chain APIs, kthreads, randomness, and the shared selftest harness.
- Risks/study notes: tests intentionally exercise garbage collection of signaled chain prefixes and concurrent `find_seqno()` access. The race test keeps separate arrays of raw fences and chain heads, making ownership and `dma_fence_put()` ordering worth following closely.

## `sources/bpf-next/drivers/dma-buf/st-dma-fence-unwrap.c`
- Purpose: validates fence unwrapping and merge behavior across plain fences, arrays, chains, duplicate contexts, and ordering edge cases.
- Key symbols/config: mock creators `__mock_fence()`, `mock_array()`, `mock_chain()`, top-level `dma_fence_unwrap()`.
- Dependencies/integration: exercises `dma_fence_unwrap_for_each()` and `dma_fence_unwrap_merge()` from the core unwrap code.
- Risks/study notes: many tests consume fence references while iterating, so they double as ownership/lifetime checks. Sequence-number tests verify dedup keeps the later fence per context, not insertion order.

## `sources/bpf-next/drivers/dma-buf/st-dma-fence.c`
- Purpose: validates the base DMA fence primitive: signaling, callback registration/removal, status/error reporting, waits, stub fences, and callback races.
- Key symbols/config: `mock_fence()`, callback struct `simple_cb`, timer-driven wait test, multithreaded `race_signal_callback()`, top-level `dma_fence()`.
- Dependencies/integration: depends on core fence APIs, kthreads, timers, RCU-safe fence publication, and the shared selftest harness.
- Risks/study notes: the race test targets ordering between signaling and callback attachment across two threads, using RCU-published fence pointers and explicit callback completion waits. `mock_ops` omit custom release, intentionally exercising the core default release path.

## `sources/bpf-next/drivers/dma-buf/st-dma-resv.c`
- Purpose: validates reservation-object locking, signaling visibility, iterator behavior, restart behavior for unlocked iteration, and fence extraction.
- Key symbols/config: shared `fence_lock`, `alloc_fence()`, per-usage tests `test_signaling`, `test_for_each`, `test_for_each_unlocked`, `test_get_fences`, top-level `dma_resv()`.
- Dependencies/integration: exercises `dma_resv_*` APIs across all `enum dma_resv_usage` values using the common selftest harness.
- Risks/study notes: unlocked iteration deliberately corrupts `cursor.fences` once to force restart handling. Tests hold a single external spinlock for all mock fences, which keeps the focus on reservation semantics rather than fence implementation details.
