## `sources/bpf-next/include/linux/devm-helpers.h`
Purpose: tiny helper header for device-managed workqueue teardown. It wraps `INIT_DELAYED_WORK`/`INIT_WORK` plus `devm_add_action()` so work items are auto-cancelled on device detach.

Important symbols: `devm_delayed_work_autocancel()`, `devm_work_autocancel()`, and the cleanup callbacks `devm_delayed_work_drop()` / `devm_work_drop()`. Dependencies are `struct device`, workqueue APIs, and `devm_add_action()` from the driver core.

Integration role: lets drivers stay consistently in the devm lifetime model instead of mixing manual `cancel_*_sync()` with devm-managed IRQs/resources. Main risk is explicitly documented: devm cleanup happens after `remove()`, so dependent resources can still race if some pieces are manually torn down earlier.

Study notes: the header is mostly policy guidance; the value is in the comment explaining why mixed manual/devm unwinding can create hard-to-reproduce post-remove IRQ/work races.

## `sources/bpf-next/include/linux/devpts_fs.h`
Purpose: public kernel interface for devpts/Unix98 PTY helpers. Most declarations exist only when `CONFIG_UNIX98_PTYS` is enabled.

Important symbols: `devpts_mntget()`, `devpts_acquire()/release()`, PTY index allocation helpers, PTY dentry lifecycle (`devpts_pty_new()`, `devpts_pty_kill()`), private-data accessor `devpts_get_priv()`, and `ptm_open_peer()`. The disabled-config fallback only stubs `ptm_open_peer()` to `-EIO`.

Integration role: pty and filesystem code use this as the shared boundary to devpts internals without exposing structure layouts. Risk is configuration sensitivity: only one API gets a stub in the `#else`, so callers of the other functions must already be gated by `CONFIG_UNIX98_PTYS`.

Study notes: `struct pts_fs_info` is intentionally opaque here; ownership and mount semantics live elsewhere.

## `sources/bpf-next/include/linux/dfl.h`
Purpose: bus/device API for DFL (Device Feature List) FPGA devices and drivers. It defines both the device object model and driver registration surface.

Important symbols: `enum dfl_id_type`, `struct dfl_device`, `struct dfl_driver`, `to_dfl_dev()`, `dfl_driver_register()`, `module_dfl_driver()`, and `dfh_find_param()`. Dependencies are the generic driver model and module device tables.

Integration role: feature drivers bind against DFL subdevices using `id_table` matching and `probe/remove` callbacks. Risk areas are ABI-like structure fields such as `mmio_res`, `irqs`, `dfh_version`, and opaque parameter blobs (`param_size`/`params`), which require strict producer/consumer agreement.

Study notes: this file is interface-only; actual bus semantics and `struct dfl_fpga_cdev` ownership are not visible here.

## `sources/bpf-next/include/linux/dibs.h`
Purpose: large interface definition for DIBS, a “Direct Internal Buffer Sharing” fabric abstraction. It defines client/device contracts, data structures for shared buffers/events, and registration APIs.

Important symbols: `struct dibs_dmb`, `enum dibs_event_type/subtype`, `struct dibs_client_ops`, `struct dibs_dev_ops`, `struct dibs_dev`, `dibs_register_client()`, `dibs_dev_alloc()/add()/del()`, and helpers `dibs_set_priv()/dibs_get_priv()`. Dependencies include `struct device`, UUIDs, DMA addresses, spinlocks, and list management.

Integration role: clients register once and receive device add/remove/event/IRQ callbacks; device drivers implement the rich `dibs_dev_ops` table for buffer registration, remote reachability, synchronous writes, optional event signaling, and optional mapped remote buffers. Risks are substantial: IRQ-context callbacks, per-client indexing via `client->id`, fixed `MAX_DIBS_CLIENTS`, mixed deprecated VLAN fields, and comments that already flag confusing API pieces (`attach_dmb()` TODOs and stale “ism” wording).

Study notes: the header is effectively a subsystem spec; several comments are as important as the prototypes because they define ownership, lifetime, and callback context constraints.

## `sources/bpf-next/include/linux/digsig.h`
Purpose: minimal digital-signature verification API plus wire-format headers for public keys and signatures. It is guarded by `CONFIG_SIGNATURE`.

Important symbols: `enum pubkey_algo`, `enum digest_algo`, packed `struct pubkey_hdr`, packed `struct signature_hdr`, and `digsig_verify()`. Dependencies are `struct key` and keyring infrastructure.

Integration role: consumers can pass a keyring, signature blob, and digest blob into `digsig_verify()` without knowing the implementation details. Risks: algorithm enums are tiny (`RSA`, `SHA1`, `SHA256` only here), structs are packed variable-length formats with `mpi[]`, and the disabled-config stub returns `-EOPNOTSUPP`.

Study notes: this header is interface-focused; parsing and trust policy are not visible, so any format validation assumptions must come from implementation code elsewhere.

## `sources/bpf-next/include/linux/dim.h`
Purpose: public API for DIM, the adaptive interrupt moderation logic used by networking and RDMA paths. It exposes tuning state, moderation profiles, statistics/sampling structures, and entry points.

Important symbols: moderation/profile constants, `IS_SIGNIFICANT_DIFF`, `BIT_GAP`, `struct dim_cq_moder`, `struct dim_irq_moder`, `struct dim_sample`, `struct dim_stats`, `struct dim`, the several DIM state enums, and APIs such as `net_dim_init_irq_moder()`, `net_dim_setting()`, `dim_calc_stats()`, `net_dim()`, and `rdma_dim()`. Dependencies include `ktime`, workqueues, RCU, and `struct net_device`.

Integration role: device drivers collect samples, feed them into DIM, and apply returned RX/TX moderation profiles from worker context. Risks are mostly semantic: the algorithm relies on correct event/sample accounting, the work item must be cancelled explicitly with `net_dim_work_cancel()`, and profile arrays/modes must match the consumer’s hardware capabilities.

Study notes: `dim_update_sample()` and `dim_update_sample_with_comps()` show the expected sampling contract; the header carries most of the state-machine vocabulary needed to read implementations.

## `sources/bpf-next/include/linux/dio.h`
Purpose: HP300 DIO bus definitions for legacy hardware discovery and driver binding. It models devices, the single DIO bus, resource layout, ID constants, and driver registration helpers.

Important symbols: `struct dio_dev`, `struct dio_bus`, `struct dio_driver`, `struct dio_device_id`, resource/ID macros (`DIO_IDOFF`, `DIO_SIZE`, `DIO_ENCODE_ID`, `DIO_WILDCARD`), a long table of DIO/DIO-II IDs, and APIs such as `dio_register_driver()` and `dio_find()`. Dependencies include generic device model pieces and HP300 architecture headers like `asm/hp300hw.h`.

Integration role: architecture code enumerates boards and exposes them via `dio_bus`, while drivers match on `dio_device_id` and use `dio_request_device()` plus per-device drvdata helpers. Risks: heavy architecture coupling, no real DIO-II support despite macros, and lots of hardware assumptions encoded as register offsets and select-code address formulas.

Study notes: much of the file is documentation-by-constants; the comments around address layout and select codes are essential for understanding the bus.

## `sources/bpf-next/include/linux/dirent.h`
Purpose: kernel definition of the 64-bit directory entry layout used by getdents-style interfaces.

Important symbols: `struct linux_dirent64` with `d_ino`, `d_off`, `d_reclen`, `d_type`, and flexible `d_name[]`. There are no helper functions or config branches.

Integration role: filesystem/syscall code can share the exact ABI layout from one place. Risk is ABI sensitivity: field sizes and ordering must remain stable.

Study notes: this file is intentionally tiny and purely structural.

## `sources/bpf-next/include/linux/dlm.h`
Purpose: kernel API for the distributed lock manager. It defines lockspace lifecycle, recovery callbacks, and asynchronous lock/unlock operations.

Important symbols: `struct dlm_slot`, `struct dlm_lockspace_ops`, `dlm_new_lockspace()`, release-option constants, `dlm_release_lockspace()`, `dlm_lock()`, and `dlm_unlock()`. Dependencies come from `<uapi/linux/dlm.h>` for the public lock types/flags and status blocks.

Integration role: kernel subsystems create or join a named lockspace, optionally receive recovery phase callbacks, then submit asynchronous lock requests with AST/BAST handlers. Risks: callback context and recursion are explicitly called out, `DLM_LSFL_SOFTIRQ` changes callback context strength, and `dlm_lock()` returning 0 only means “queued”, not “granted”.

Study notes: the extensive comments are the contract. This header is less about types than about exact lifecycle and callback semantics.

## `sources/bpf-next/include/linux/dlm_plock.h`
Purpose: POSIX lock shim API layered on top of DLM lockspaces.

Important symbols: `dlm_posix_lock()`, `dlm_posix_unlock()`, `dlm_posix_cancel()`, and `dlm_posix_get()`. Dependencies are the DLM lockspace type from `<uapi/linux/dlm_plock.h>`, plus `struct file` and `struct file_lock`.

Integration role: clustered filesystems can route POSIX byte-range locking through DLM using a numeric object identifier (`u64 number`) plus normal VFS file-lock structures. Risk is that this header provides no fallback or extra contract text; behavior details are implementation-defined elsewhere.

Study notes: this is a narrow bridge interface, not a full locking model description.

## `sources/bpf-next/include/linux/dm-bufio.h`
Purpose: buffered block I/O cache API for device-mapper users. It exposes client creation, cached block read/write/new accessors, dirty tracking, flushing, discard/flush operations, and metadata accessors.

Important symbols: `struct dm_bufio_client`, `struct dm_buffer`, `DM_BUFIO_CLIENT_NO_SLEEP`, `dm_bufio_client_create()/destroy()`, `dm_bufio_read()/get()/new()`, `dm_bufio_release()`, dirty/flush functions, forget helpers, and query helpers like `dm_bufio_get_block_data()`. Dependencies include block devices, sectors, and the lower-level `dm_io_client` type.

Integration role: DM targets can cache fixed-size on-disk blocks with auxiliary per-buffer storage and writeback callbacks. Risks are explicit in the warning comment: there are strict buffer-holding limits to avoid deadlocks, and dirty data may be written before the explicit flush call due to memory pressure.

Study notes: ownership is important: callers hold a `struct dm_buffer *` token and must release it before the returned data pointer becomes invalid.

## `sources/bpf-next/include/linux/dm-dirty-log.h`
Purpose: pluggable dirty-region log interface for device-mapper mirror/replication logic. It defines both the runtime log object and the registration API for log implementations.

Important symbols: `region_t`, `struct dm_dirty_log`, `struct dm_dirty_log_type`, the rich method table (`ctr`, suspend/resume hooks, region state predicates, flush, mark/clear, recovery helpers, status, remote recovery check), and registration/creation APIs. Dependencies are `struct dm_target`, device-mapper core types, module ownership, and list management.

Integration role: mirror-like targets instantiate a named dirty-log backend and use it to track dirty, in-sync, and recovering regions. Risks center on blocking behavior and contract precision: many callbacks may sleep, `in_sync()` has a four-way return contract including `-EWOULDBLOCK`, and recovery-related callbacks are split between assignment and status reporting.

Study notes: the header is the subsystem’s plugin contract; the distinction between `in_sync()` and `get_resync_work()` is especially important.

## `sources/bpf-next/include/linux/dm-io.h`
Purpose: low-level multi-region I/O interface for device-mapper components. It abstracts sync/async I/O over several memory representations.

Important symbols: `struct dm_io_region`, `struct page_list`, `enum dm_io_mem_type`, `struct dm_io_memory`, `struct dm_io_notify`, `struct dm_io_request`, `dm_io_client_create()/destroy()`, and `dm_io()`. Dependencies include block-layer op flags, pages, bios, and DMA-like scatter/gather concepts.

Integration role: DM internals submit I/O against one or more regions using page lists, bios, virtual memory, or kernel memory buffers, optionally with per-client mempools. Risk areas: callback error reporting is via region-bitsets, and the union-based memory description requires the caller to align `type`, `offset`, and `ptr` correctly.

Study notes: this header is intentionally generic; most policy lives in the caller that prepares `dm_io_request`.

## `sources/bpf-next/include/linux/dm-kcopyd.h`
Purpose: asynchronous block copying/zeroing helper for device-mapper. It exposes client creation, throttling support, copy/zero submission, and callback marshalling through the kcopyd thread.

Important symbols: `DM_KCOPYD_MAX_REGIONS`, flags `DM_KCOPYD_IGNORE_ERROR` and `DM_KCOPYD_WRITE_SEQ`, `struct dm_kcopyd_throttle`, `DECLARE_DM_KCOPYD_THROTTLE_WITH_MODULE_PARM`, `dm_kcopyd_client_create()/destroy()/flush()`, `dm_kcopyd_copy()`, callback helpers, and `dm_kcopyd_zero()`. Dependencies include `dm-io.h` for region definitions.

Integration role: higher-level DM targets hand off replication/migration style copies to a central service with optional shared throttling. Risks: async completion reports split read vs per-destination write errors, module-parameter throttle macros create global-ish mutable state, and the callback preparation path must not be used in interrupt context.

Study notes: the callback helper pair is a small but important pattern for deferring completion work safely into kcopyd context.

## `sources/bpf-next/include/linux/dm-region-hash.h`
Purpose: dirty-region hash API used by DM mirroring/recovery code. It manages region states, queued bios, pending counts, and recovery flow around a `dm_dirty_log`.

Important symbols: `enum dm_rh_region_states`, `dm_region_hash_create()/destroy()`, mapping helpers between bios/regions/sectors, state getters/setters, `dm_rh_flush()`, pending count helpers, delay/NOSYNC marking, and the recovery start/end control functions. Dependencies are `dm-dirty-log.h`, `struct bio`, and `struct bio_list`.

Integration role: this sits between mirrored I/O submission and the dirty-log backend, deciding which regions are clean, dirty, recovering, or out of sync. Risks: many interfaces have side effects on both in-memory state and the dirty log, and recovery is split into preparation/quiesce/start/end phases that callers must sequence correctly.

Study notes: the API shape suggests concurrency-heavy behavior, but locking details are not visible here.

## `sources/bpf-next/include/linux/dm-verity-loadpin.h`
Purpose: small bridge between dm-verity trust information and the LoadPin security mechanism.

Important symbols: global list `dm_verity_loadpin_trusted_root_digests`, variable-sized `struct dm_verity_loadpin_trusted_root_digest`, and `dm_verity_loadpin_is_bdev_trusted()`. Dependencies are list management and `struct block_device`.

Integration role: security code can check whether a block device is trusted based on dm-verity-root digest tracking. Risk is config gating: when `CONFIG_SECURITY_LOADPIN_VERITY` is off, trust checks hard-return `false`.

Study notes: the list is externally visible, so other code can inspect or populate trusted root digests without needing structure internals beyond `len` and `data[]`.

## `sources/bpf-next/include/linux/dm9000.h`
Purpose: platform-data definition for the DM9000 Ethernet device. It encodes board-specific flags, MAC address provisioning, and optional custom I/O routines.

Important symbols: the `DM9000_PLATF_*` flags and `struct dm9000_plat_data` with `dev_addr`, `inblk`, `outblk`, and `dumpblk`. Dependency is primarily Ethernet address sizing from `<linux/if_ether.h>`.

Integration role: platform devices hand one of these structs to the DM9000 driver through `platform_data`. Risk areas are old-style platform-data coupling and the possibility of board code supplying nonstandard block-I/O callbacks.

Study notes: this is a classic legacy platform header; there is no DT/property-based surface here.

## `sources/bpf-next/include/linux/dma-buf-mapping.h`
Purpose: helper API for turning physical vector ranges into an `sg_table` for dma-buf attachments, plus freeing that mapping.

Important symbols: `dma_buf_phys_vec_to_sgt()` and `dma_buf_free_sgt()`. Dependencies include dma-buf attachments, P2PDMA providers, `phys_vec`, scatterlists, and DMA direction.

Integration role: exporters/importers dealing with physical vectors or peer-to-peer memory can build scatter-gather views compatible with the dma-buf mapping model. Risk is that the file assumes the caller already understands P2PDMA vs normal memory constraints; there is no safety commentary here.

Study notes: this header is a narrow helper layer around dma-buf/sg machinery, not a full subsystem entry point.

## `sources/bpf-next/include/linux/dma-buf.h`
Purpose: central shared-buffer framework API. It defines exporter ops, the `struct dma_buf` object, attachment/importer interfaces, export metadata, and all core attach/map/CPU-access/vmap/file-descriptor helpers.

Important symbols: `struct dma_buf_ops`, `struct dma_buf`, `struct dma_buf_attach_ops`, `struct dma_buf_attachment`, `struct dma_buf_export_info`, `DEFINE_DMA_BUF_EXPORT_INFO`, `get_dma_buf()`, `dma_buf_is_dynamic()`, and the long set of `dma_buf_*` functions. Dependencies span files, scatterlists, reservation objects, fences, waitqueues, P2PDMA, memory mapping, and generic devices.

Integration role: exporters publish sharable buffers; importers attach devices, map attachments, synchronize CPU access, and obey `dma_resv` fencing rules. Risks are mostly lifecycle and synchronization complexity: optional vs mandatory ops differ, dynamic importers must hold `dma_resv` locks for map/unmap, mmap coherence is delegated to exporter policy, and several comments warn about buffer moves, pinning, peer-to-peer restrictions, and implicit sync semantics.

Study notes: the comments are the API contract. In practice, understanding `resv`, `attach`/`pin`/`map_dma_buf`, and CPU-access callbacks is necessary before reading implementations.

## `sources/bpf-next/include/linux/dma-direct.h`
Purpose: internal helpers for the direct DMA-mapping backend and IOMMU code. It handles DMA-range translations, encryption-aware phys<->DMA conversion, capability checks, and allocation entry points.

Important symbols: `struct bus_dma_region`, `translate_phys_to_dma()`, `translate_dma_to_phys()`, `dma_range_map_min/max()`, `phys_to_dma[_unencrypted]()`, `dma_to_phys()`, `force_dma_unencrypted()`, `dma_capable()`, and the `dma_direct_*` allocation/support prototypes. Dependencies include `device.dma_range_map`, SWIOTLB, memblock PFN state, and memory-encryption helpers.

Integration role: low-level DMA code uses this as the common translation layer when a device is not behind a more complex IOMMU mapping scheme. Risks: translation loops silently return `DMA_MAPPING_ERROR` or `(phys_addr_t)-1` on missing mappings, capability checks depend on masks and RAM-vs-non-RAM distinction, and encryption behavior changes based on arch configuration.

Study notes: this header is explicitly not for ordinary drivers; it encodes backend internals and architecture hooks.

## `sources/bpf-next/include/linux/dma-direction.h`
Purpose: canonical enumeration of DMA transfer direction plus a validator.

Important symbols: `enum dma_data_direction` and `valid_dma_direction()`. There are no dependencies beyond basic C types.

Integration role: shared by DMA APIs, dma-buf, and mapping backends to label ownership/cache direction semantics. Risk is minimal; `DMA_NONE` exists but `valid_dma_direction()` intentionally rejects it.

Study notes: useful mostly because many other headers depend on the exact enum values.

## `sources/bpf-next/include/linux/dma-fence-array.h`
Purpose: container fence type that aggregates multiple fences and signals based on them.

Important symbols: `struct dma_fence_array_cb`, `struct dma_fence_array`, `to_dma_fence_array()`, iterator macro `dma_fence_array_for_each`, allocation/init/create helpers, `dma_fence_match_context()`, and traversal helpers `dma_fence_array_first()/next()`. Dependencies include the base fence API and `irq_work`.

Integration role: drivers or sync code can bundle several fences into one object without flattening them manually. Risks: `callbacks[]` is a counted flexible array sized by `num_fences`, and code must distinguish between arrays and plain fences when iterating.

Study notes: this is one of the fence container forms referenced by `dma-fence.h` and unwrapped by `dma-fence-unwrap.h`.

## `sources/bpf-next/include/linux/dma-fence-chain.h`
Purpose: container fence representing a timeline/linked chain of fences.

Important symbols: `struct dma_fence_chain`, `to_dma_fence_chain()`, `dma_fence_chain_contained()`, specialized allocator macro `dma_fence_chain_alloc()`, `dma_fence_chain_free()`, iterator macro `dma_fence_chain_for_each`, and helpers `dma_fence_chain_walk()`, `dma_fence_chain_find_seqno()`, `dma_fence_chain_init()`. Dependencies are the base fence API, RCU, `irq_work`, and slab allocation.

Integration role: lets code represent ordered fence history while keeping sequence numbers and previous links. Risks: ownership is subtle because an allocated-but-uninitialized chain must be freed with `dma_fence_chain_free()`, but initialized/published chains must use refcounted `dma_fence_put()`; also `prev` is RCU-protected.

Study notes: unlike arrays, chains preserve ordering semantics and are intended for timeline traversal.

## `sources/bpf-next/include/linux/dma-fence-unwrap.h`
Purpose: deep-iterator support for recursively unwrapping fence containers (chains and arrays) into flat fence iteration/merge operations.

Important symbols: `struct dma_fence_unwrap`, `dma_fence_unwrap_first()/next()`, iterator macro `dma_fence_unwrap_for_each`, `__dma_fence_unwrap_merge()`, `dma_fence_dedup_array()`, and convenience macro `dma_fence_unwrap_merge(...)`. Dependencies are the fence container types, though the header only forward-declares `struct dma_fence`.

Integration role: code that wants every underlying fence rather than container nodes can use this without manual type branching. Risk is mostly algorithmic: callers merging many containers allocate cursor arrays on the stack via the macro.

Study notes: this is a utility layer that complements `dma_fence_array_for_each` and `dma_fence_chain_for_each`.

## `sources/bpf-next/include/linux/dma-fence.h`
Purpose: core software synchronization primitive for async DMA-style completion tracking. It defines the base `struct dma_fence`, callback and ops types, signaling/waiting APIs, ordering helpers, and container-type detection.

Important symbols: `struct dma_fence`, `enum dma_fence_flag_bits`, `struct dma_fence_cb`, `struct dma_fence_ops`, init/release APIs, refcount helpers, RCU-safe getters, lock helpers, signaling and callback functions, wait functions, status/error helpers, timestamp helper, context allocation, and container checks (`dma_fence_is_array/chain/container`). Dependencies are extensive: RCU, waitqueues, krefs, timekeeping, seqfiles, and lockdep.

Integration role: this is the synchronization base reused by dma-buf, dma-resv, GPU/accelerator drivers, and fence-container types. Risks are high and explicitly documented: external data must not be touched after signaling without RCU protection, callbacks and `enable_signaling` race with last-reference release, sequence-number comparison has 32-bit vs 64-bit modes, and `error` must be set before signaling.

Study notes: the comments are essential. The distinction between “signaled flag”, “ops->signaled fastpath”, and actual software-signaling enablement is central to correct usage.

## `sources/bpf-next/include/linux/dma-heap.h`
Purpose: allocation interface for DMA-BUF heaps. It defines heap exporter ops and minimal heap metadata helpers.

Important symbols: `struct dma_heap_ops`, `struct dma_heap_export_info`, `dma_heap_get_drvdata()`, `dma_heap_get_name()`, `dma_heap_add()`, and global `mem_accounting`. Dependencies are small here, but the `allocate` op returns a `struct dma_buf *`.

Integration role: heap implementations register named allocators, and callers receive dma-bufs from heap-specific allocation policy. Risk is that only allocation is modeled here; lifetime and buffer semantics come from dma-buf, so implementers must bridge both APIs correctly.

Study notes: this header is deliberately thin; the real complexity is inherited from `dma-buf.h`.

## `sources/bpf-next/include/linux/dma-map-ops.h`
Purpose: internal contract for DMA mapping backends (`struct dma_map_ops`) and architecture/helper glue around them.

Important symbols: `struct dma_map_ops`, `get_dma_ops()/set_dma_ops()`, CMA/coherent/global-pool helpers, common allocation/mmap/remap helpers, DMA-contiguous reservation APIs, coherency helpers, kmalloc safety checks, arch hooks for syncing, direct mapping, setup/teardown, and `dma_dummy_ops`. Dependencies cover devices, page tables, slab, CMA, coherent pools, and many architecture config options.

Integration role: architecture code and DMA backends populate these ops to implement the public DMA API seen in `dma-mapping.h`. Risks: this file is dense with config-dependent stubs, so behavior varies heavily by build; the kmalloc bounce heuristics also encode subtle non-coherent DMA safety rules.

Study notes: this is not driver-facing. The main study value is understanding which public DMA APIs eventually dispatch through which ops.

## `sources/bpf-next/include/linux/dma-mapping.h`
Purpose: primary driver-facing DMA mapping API. It defines DMA attributes, `DMA_MAPPING_ERROR`, mapping/allocation/sync functions, IOVA helpers, convenience wrappers, mask/segment helpers, and noncontiguous/page-based allocation helpers.

Important symbols: all `DMA_ATTR_*` flags, `struct dma_iova_state`, core APIs like `dma_map_page_attrs()`, `dma_alloc_attrs()`, `dma_sync_*()`, `dma_set_mask*()`, `dma_alloc_noncontiguous()`, `dma_alloc_pages()`, wrapper macros like `dma_map_single`, and alignment/group helpers like `__dma_from_device_group_begin/end`. Dependencies include `struct device`, pages, scatterlists, the direction enum, and optional IOMMU-DMA support.

Integration role: nearly every DMA-capable driver uses this layer to translate CPU-visible memory into device-visible DMA addresses and back, including cache maintenance and mask negotiation. Risks are numerous: config-dependent stubs when `CONFIG_HAS_DMA` is off, vmalloc memory is explicitly rejected by `dma_map_single_attrs()`, sync requirements depend on device coherency and build options, and attributes like `DMA_ATTR_MMIO`, `DMA_ATTR_REQUIRE_COHERENT`, and `DMA_ATTR_CC_SHARED` materially change correctness assumptions.

Study notes: this file is the operational face of the DMA subsystem; many subtleties are encoded in small inline wrappers and comments rather than large structures.

## `sources/bpf-next/include/linux/dma-resv.h`
Purpose: reservation-object API used by dma-buf and driver memory managers to track and query synchronization fences by usage class.

Important symbols: `enum dma_resv_usage`, helper `dma_resv_usage_rw()`, `struct dma_resv`, `struct dma_resv_iter`, iterator helpers/macros, lock wrappers (`dma_resv_lock*`, `dma_resv_unlock`, `dma_resv_trylock`), and fence-management APIs such as `dma_resv_reserve_fences()`, `dma_resv_add_fence()`, `dma_resv_get_fences()`, `dma_resv_wait_timeout()`, and `dma_resv_set_deadline()`. Dependencies are ww_mutex, seqlock/RCU-style iteration, and dma-fence.

Integration role: buffer owners record pending work fences with usage levels (`KERNEL`, `WRITE`, `READ`, `BOOKKEEP`), and importers/query code retrieve the relevant subset for implicit or explicit synchronization. Risks: usage ordering is nontrivial but critical, unlocked iterators can restart under modification, and callers must reserve fence slots before reaching points of no return in submission.

Study notes: the comments explain the semantics better than the types do; understanding promotion rules and iterator restart behavior is key.

## `sources/bpf-next/include/linux/dma/amd_xdma.h`
Purpose: minimal API for AMD XDMA user interrupt management on platform devices.

Important symbols: `xdma_enable_user_irq()`, `xdma_disable_user_irq()`, and `xdma_get_user_irq()`. Dependencies are `platform_device` and interrupt types.

Integration role: platform-side consumers can enable, disable, or resolve user IRQ lines exposed by the XDMA core. Risk: the interface is intentionally sparse; caller expectations about IRQ numbering and lifetime must come from the implementation.

Study notes: this is a narrow integration header, not a controller model.

## `sources/bpf-next/include/linux/dma/dw.h`
Purpose: platform integration header for the Synopsys DesignWare DMA controller core.

Important symbols: opaque `struct dw_dma`, `struct dw_dma_chip`, and exported probe/remove entry points for both DW DMAC and Intel `idma32` variants, with `CONFIG_DW_DMAC_CORE` stubs. Dependencies include clocks, device model, DMAEngine, and platform data from `linux/platform_data/dma-dw.h`.

Integration role: platform drivers fill `dw_dma_chip` (device, IRQ, regs, clock, pdata) and hand it to the core probe/remove functions. Risks are classic glue-layer ones: all hardware resources must be set up before probe, and the disabled-config stubs return `-ENODEV` or no-op.

Study notes: the header is more about embedding the common core into platform wrappers than about DMA programming itself.

## `sources/bpf-next/include/linux/dma/edma.h`
Purpose: platform integration API for Synopsys DesignWare eDMA/HDMA. It models register/data/link-list regions, platform-specific callbacks, chip flags, map formats, and probe/remove entry points.

Important symbols: `EDMA_MAX_WR_CH`, `EDMA_MAX_RD_CH`, `struct dw_edma_region`, `struct dw_edma_plat_ops`, `enum dw_edma_map_format`, `enum dw_edma_chip_flags`, `struct dw_edma_chip`, and `dw_edma_probe()/remove()` with config stubs. Dependencies include devices, DMAEngine, IRQ mapping, and address translation callbacks.

Integration role: platform/PCI wrappers describe the eDMA register base, descriptor/data memory regions, IRQ topology, and format quirks, then invoke the common core. Risks: the struct is large and hardware-specific, with multiple arrays that must match channel counts and map format; `cfg_non_ll` also hints that non-linked-list mode affects behavior.

Study notes: the `pci_address` callback and `mf` field are the key clues that this core supports several hardware register/layout variants.

## `sources/bpf-next/include/linux/dma/hsu.h`
Purpose: integration API for Intel High Speed UART DMA.

Important symbols: `struct hsu_dma_chip`, internal-user helpers `hsu_dma_get_status()` and `hsu_dma_do_irq()`, plus platform probe/remove functions with `CONFIG_HSU_DMA` stubs. Dependencies include platform data, I/O-mapped registers, and the generic device model.

Integration role: a platform driver describes the register window and IRQ, then hands control to the HSU DMA core; other internal code can query per-channel status or dispatch IRQ handling. Risks: several stubs return success-like values even when the feature is disabled, so callers must be careful about build assumptions.

Study notes: the comment says `pdata` but the struct as shown does not contain a `pdata` field, which is a small documentation/API drift worth noticing.

## `sources/bpf-next/include/linux/dma/idma64.h`
Purpose: trivial identifier header for Intel LPSS integrated 64-bit DMA.

Important symbols: only `LPSS_IDMA64_DRIVER_NAME` defined as `"idma64"`. No dependencies beyond the include guard.

Integration role: shared string constant for driver naming or matching. Risk is negligible.

Study notes: this is purely a symbolic constant header.

## `sources/bpf-next/include/linux/dma/imx-dma.h`
Purpose: i.MX DMA client-facing definitions, mostly for SDMA peripheral typing and per-channel configuration.

Important symbols: `enum sdma_peripheral_type`, `enum imx_dma_prio`, `struct imx_dma_data`, helpers `imx_dma_is_ipu()` / `imx_dma_is_general_purpose()`, and `struct sdma_peripheral_config` for multi-FIFO audio/peripheral layouts. Dependencies include DMAEngine, scatterlists, devices, and string-based device/driver names.

Integration role: client drivers describe request lines, peripheral type, priority, and special FIFO layouts to the i.MX DMA engine. Risks: the helper predicates rely on string comparisons against device or driver names, which is brittle; audio FIFO config also packs hardware assumptions into integer fields with no validation here.

Study notes: `sdma_peripheral_config` comments are especially useful because they explain the multichannel FIFO traversal model.

## `sources/bpf-next/include/linux/dma/k3-event-router.h`
Purpose: tiny abstraction for TI K3 event-router programming.

Important symbols: `struct k3_event_route_data` with a private pointer and `set_event()` callback. Dependencies are only basic integer types.

Integration role: code can pass around a generic event-route handle without knowing the underlying router implementation. Risk is low but the interface is minimal and callback-only.

Study notes: this is a classic opaque callback adapter header.

## `sources/bpf-next/include/linux/dma/k3-psil.h`
Purpose: PSI-L endpoint configuration API for TI K3 UDMA/PKTDMA style hardware.

Important symbols: `K3_PSIL_DST_THREAD_ID_OFFSET`, `enum udma_tp_level`, `enum psil_endpoint_type`, `struct psil_endpoint_config`, and `psil_set_new_ep_config()`. Dependencies include basic types and `struct device`.

Integration role: drivers can describe endpoint mode, throughput class, packet/TR mode, PDMA quirks, PS-data usage, and mapped-channel/flow layout, then register an updated config by name. Risks: many fields are hardware-semantics-heavy bitfields and IDs, so mismatches will be subtle; mapped-channel flow fields must be self-consistent.

Study notes: the comments are effectively the schema for PSIL endpoint descriptors.

## `sources/bpf-next/include/linux/dma/k3-udma-glue.h`
Purpose: high-level glue API around TI K3 UDMA TX/RX channels, rings, flows, and CPPI5 descriptor handling.

Important symbols: `struct k3_udma_glue_tx_channel_cfg`, opaque TX/RX channel types, the TX request/push/pop/enable/disable/reset helpers, the RX flow/channel config structs, request/release/enable/disable/push/pop/reset functions, and DMA<->CPPI5 address translation helpers. Dependencies include K3 ring accelerator APIs, CPPI5 descriptors, device tree nodes, DMA addresses, and TI-specific ring/flow semantics.

Integration role: client drivers ask the glue layer for named or thread-bound TX/RX channels, configure flows/rings, then push and reclaim host descriptors through a more ergonomic interface than raw UDMA programming. Risks: the interface is broad and highly stateful; remote RX channels, flow ID allocation rules, teardown synchronization, and per-flow IRQ handling must all be matched carefully.

Study notes: this header is one of the denser TI integration surfaces; understanding TX vs RX ownership, ring IDs, and flow indexing is necessary before tracing call sites.

## `sources/bpf-next/include/linux/dma/mxs-dma.h`
Purpose: small helper header for the MXS DMA engine, mainly for PIO-style transfers over the DMAEngine API.

Important symbols: `MXS_DMA_CTRL_WAIT4END`, `MXS_DMA_CTRL_WAIT4RDY`, and `mxs_dmaengine_prep_pio()`. Dependency is DMAEngine.

Integration role: callers can prepare a PIO descriptor by passing PIO words through the `dmaengine_prep_slave_sg()` path with `DMA_TRANS_NONE`, without doing the unsafe cast themselves. Risk: the helper still relies on reinterpret-casting a `u32 *` as a `struct scatterlist *`, so the abstraction documents an unconventional API contract rather than eliminating it.

Study notes: the comment is the real value here; it explains a non-obvious calling convention.

## `sources/bpf-next/include/linux/dma/pxa-dma.h`
Purpose: simple request-parameter definitions for PXA DMA channels.

Important symbols: `enum pxad_chan_prio` and `struct pxad_param` (`drcmr`, `prio`). No other dependencies or helpers.

Integration role: clients request DMA channels with a required requestor line and minimum acceptable priority. Risk is small; the main semantic detail is that granted priority may be higher than requested.

Study notes: this is a pure configuration schema header.

## `sources/bpf-next/include/linux/dma/qcom-gpi-dma.h`
Purpose: peripheral-specific config payloads for Qualcomm GPI DMA SPI and I2C transfers.

Important symbols: `enum spi_transfer_cmd`, `struct gpi_spi_config`, `enum i2c_op`, and `struct gpi_i2c_config`. Dependencies are basic integer and boolean types.

Integration role: clients package protocol-level knobs such as clocking, packing, duplex/read/write mode, chip select, receive lengths, and multi-message state into structs likely consumed by a DMAEngine slave config path. Risks: many fields are plain integers/bytes with no local validation or explicit units, so misuse is easy.

Study notes: the structs are effectively transport descriptors for protocol-aware DMA engines.

## `sources/bpf-next/include/linux/dma/qcom_adm.h`
Purpose: minimal peripheral config struct for Qualcomm ADM DMA.

Important symbols: `struct qcom_adm_peripheral_config` with `crci` and `mux`. Dependencies are only fixed-width integers.

Integration role: client code can pass controller request/channel-routing information into the ADM DMA engine. Risk is negligible from this header alone.

Study notes: extremely thin, likely intended for embedding in a larger slave-config path.

## `sources/bpf-next/include/linux/dma/qcom_bam_dma.h`
Purpose: command-element format helpers for Qualcomm BAM DMA.

Important symbols: `struct bam_cmd_element`, `enum bam_command_type`, and helper inlines `bam_prep_ce_le32()` / `bam_prep_ce()`. Dependencies include endianness helpers from `<asm/byteorder.h>`.

Integration role: callers fill BAM command elements for register read/write operations with correct little-endian encoding, command placement, and default full mask. Risks: only 24 bits of address are encoded into `cmd_and_addr`, and the helpers always set `mask` to all ones.

Study notes: the inline helpers are the main implementation logic visible here and define the on-wire/descriptor layout.

## `sources/bpf-next/include/linux/dma/sprd-dma.h`
Purpose: configuration schema for Spreadtrum DMA, especially its two-stage transfer and linked-list modes.

Important symbols: flag-packing macros (`SPRD_DMA_FLAGS` and shifts), enums for channel mode, trigger mode, request mode, and interrupt type, plus `struct sprd_dma_linklist`. Dependencies are basic types and `phys_addr_t`.

Integration role: clients describe complex controller behavior such as source/destination staged channels, hardware-triggered chained execution, request granularity, interrupt selection, and linked-list memory layout. Risks: this header packs a lot of hardware meaning into bitfields and enums, and the long comments show that linked-list correctness depends on memory placement and circular pointer setup.

Study notes: the comments are unusually rich and effectively document the controller programming model; the link-list diagram is the most important study aid in the file.
