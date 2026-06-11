## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_free_list.c`
- Purpose: implements PM free-list lifecycle for the PowerVR DRM driver: validate userspace create args, bind the list to a protected GEM buffer, create the matching firmware-side structure, grow it with backing pages, and handle firmware grow/reconstruct callbacks.
- Important symbols/configuration: `FREE_LIST_ENTRY_SIZE`, `FREE_LIST_ALIGNMENT`, device-specific minimums via `pvr_get_free_list_min_pages()`, `calculate_free_list_ready_pages[_locked]()`, `pvr_free_list_grow()`, `pvr_free_list_process_grow_req()`, `pvr_free_list_process_reconstruct_req()`.
- Dependencies: uses VM lookup/object resolution (`pvr_vm_context_lookup()`, `pvr_vm_find_gem_object()`), GEM allocation/mapping (`pvr_gem_object_create/vmap/vunmap/get_dma_addr`), FW object helpers (`pvr_fw_object_create_and_map`, `pvr_fw_structure_cleanup`), xarray ID allocation, and HWRT linkage through `hwrt_list`.
- Integration role: this is the host-side owner of firmware freelist state. HWRT datasets consume its FW object address, firmware sends grow/reconstruct requests keyed by `fw_id`, and cleanup synchronizes with firmware before object destruction.
- Risks: concurrency is delicate around `current_pages`/`ready_pages`; `pvr_free_list_process_grow_req()` updates counters partly outside the mutex; reconstruction rewrites firmware-visible state in place; correctness depends on alignment, DMA page iteration, and preserving the invariant that reserved `ready_pages` are subtracted from host-visible free capacity.
- Study notes: follow the create path `pvr_free_list_create()` -> FW object init -> initial `grow()`, then compare the two firmware callback paths: grow request consumes `ready_pages`, reconstruct rebuilds from `mem_block_list` and resets attached HWRT state.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_free_list.h`
- Purpose: declares the free-list object model and inline lookup/reference helpers.
- Important symbols/configuration: `struct pvr_free_list_node` tracks one allocation block; `struct pvr_free_list` holds refcount, owning device, user-provided backing object, FW object/mapping, page counts, thresholds, block list, and attached HWRTs.
- Dependencies: depends on `pvr_device`, `pvr_gem_object`, `pvr_fw_object`, `pvr_hwrt_data`, xarrays, mutexes, and UAPI create args from `pvr_drm.h`.
- Integration role: provides the contract used by ioctl code, HWRT code, and firmware callback handling. `pvr_free_list_lookup()` is per-file handle lookup; `pvr_free_list_lookup_id()` is global FW-ID lookup with `kref_get_unless_zero()` to avoid racing teardown.
- Risks: lookup comments mention “contexts” rather than freelists, suggesting copied commentary; callers must respect lifetime rules and lock requirements because mutable counters below `lock` are exposed in the struct.
- Study notes: this header is the quickest map of free-list ownership: per-file handles, per-device firmware IDs, `mem_block_list` for reconstruction, and `hwrt_list` for propagating reset/HWR state.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw.c`
- Purpose: central firmware manager: validate firmware image metadata, derive layout/device features, allocate/map FW memory, build boot/config structures, start/stop lifecycle support, and provide generic FW object allocation/mapping utilities.
- Important symbols/configuration: `FW_MAX_SUPPORTED_MAJOR_VERSION`, config heap layout (`PVR_ROGUE_FWIF_*_OFFSET`), `pvr_fw_validate()`, `layout_get_sizes()`, `pvr_fw_process()`, `pvr_fw_init()/pvr_fw_fini()`, `pvr_fw_structure_cleanup()`, and the `pvr_fw_object_*` family.
- Dependencies: relies on firmware metadata types from `pvr_fw_info.h`, processor-specific `pvr_fw_defs`, DRM MM for firmware VA allocation, GEM-backed FW objects, KCCB/FWCCB setup, trace setup, clock rate queries, and device feature/quirk parsing.
- Integration role: this is the hub between raw firmware binaries, per-architecture loaders (`meta/mips/riscv`), GPU VM mapping, and runtime recovery. Other subsystems consume FW objects created here and use cleanup/reset helpers during teardown and fault handling.
- Risks: many failure paths must unmap/destroy in strict order; `pvr_fw_object_destroy()` assumes the object is in the tracked list; `pvr_fw_object_destroy()` leaks intentionally if unmap fails; `pvr_wait_for_fw_boot()` busy-spins until timeout; layout validation checks section ranges but not overlap.
- Study notes: understand three layers separately: firmware image validation, firmware heap/object management, and runtime lifecycle. `pvr_fw_hard_reset()` is especially important because it replays each FW object’s init callback after zeroing unless `PVR_BO_FW_NO_CLEAR_ON_RESET` is set.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw.h`
- Purpose: shared firmware API and data model for all firmware processor variants.
- Important symbols/configuration: `struct pvr_fw_object`, `struct pvr_fw_defs` processor vtable, `struct pvr_fw_mem` allocation inventory, `struct pvr_fw_device` global firmware state, and helper inlines for vmap/vunmap, DMA/FW address lookup, and object size.
- Dependencies: ties together firmware info, trace state, GEM, DRM MM, and processor-specific definitions.
- Integration role: defines the abstraction boundary used by `pvr_fw.c` and the architecture-specific backends. `pvr_fw_defs` is the key polymorphic interface for mapping, address encoding, wrapper init, IRQ handling, and image processing.
- Risks: header comment on `fw_mm_node` says `@pvr_obj->lock` must be held, but implementation uses `fw_mm_lock`; lifetime of `fwif_*` CPU mappings must match create/map conventions exactly.
- Study notes: if tracing control flow, start from `pvr_fw_init()`, then inspect the `pvr_fw_defs` methods for the active processor type. This header also shows which objects persist across hard reset via init callbacks and no-clear flags.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_info.h`
- Purpose: declares the firmware metadata ABI embedded at the tail of the firmware binary.
- Important symbols/configuration: `FW_BLOCK_SIZE`, `PVR_FW_INFO_MAX_NUM_ENTRIES`, `enum pvr_fw_section_id`, `enum pvr_fw_section_type`, `PVR_FW_INFO_VERSION`, `PVR_FW_FLAGS_OPEN_SOURCE`, `struct pvr_fw_info_header`, `struct pvr_fw_layout_entry`, `struct pvr_fw_device_info_header`.
- Dependencies: pure format/header file; consumed by firmware validation and per-architecture section loading.
- Integration role: this is the contract between firmware build output and driver-side loader logic. `base_addr`, `alloc_size`, and `alloc_offset` drive segment placement into GEM-backed FW memory.
- Risks: the driver trusts a small, fixed maximum entry count and uses arithmetic on offsets/sizes; malformed metadata can still stress boundary handling if callers miss checks elsewhere.
- Study notes: the comment block explains the binary layout clearly: original image, device info before the last 4K, FW info header at `FILE_SIZE - 4K`, then layout table.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_meta.c`
- Purpose: META-specific firmware backend handling boot wrapper configuration, LDR image parsing, segment MMU/cache configuration, and FW address encoding.
- Important symbols/configuration: `ROGUE_FW_HEAP_META_SHIFT`, `pvr_meta_cr_read32()`, `process_ldr_command_stream()`, `meta_ldr_cmd_*()`, `configure_seg_mmu()`, `configure_meta_caches()`, `pvr_meta_fw_process()`, and `pvr_fw_defs_meta`.
- Dependencies: depends on META loader/layout structs (`pvr_rogue_meta.h`), CR register macros, generic FW helpers, GEM/FW address helpers, and kernel VM mapping.
- Integration role: plugs into `pvr_fw_defs`; it transforms a META `.ldr` command stream into populated FW code/data/coremem buffers and emits bootloader configuration words into the code image.
- Risks: parsing is boundary-sensitive and easy to get wrong; the shown `switch` syntax around command decode appears malformed in the excerpt and is worth checking in-tree; coremem/global alias handling is architecture-specific and easy to regress.
- Study notes: the main conceptual split is “copy/zero sections from LDR blocks” versus “construct boot args for wrapper/MMU/caches.” `pvr_meta_get_fw_addr_with_offset()` also shows META’s address-based cacheability model.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_meta.h`
- Purpose: minimal META-specific public declaration.
- Important symbols/configuration: exposes `pvr_meta_cr_read32()` for reading META registers through the slave port.
- Dependencies: only forward-declares `struct pvr_device`.
- Integration role: consumed by start/stop code for META halt/debug checks during shutdown.
- Risks: tiny API surface, but it exposes hardware register access semantics that require polling/fencing discipline from the implementation.
- Study notes: this header matters mainly because `pvr_fw_stop()` needs META-specific state to decide whether to wait for Garten idle.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_mips.c`
- Purpose: MIPS-specific firmware backend covering heap sizing, VM init/fini, ELF-based FW population, boot data patch-up, wrapper/remap programming, and FW address encoding.
- Important symbols/configuration: `ROGUE_FW_HEAP_MIPS_BASE`, `ROGUE_FW_HEAP_MIPS_SHIFT`, `ROGUE_FW_HEAP_MIPS_RESERVED_SIZE`, `pvr_mips_fw_process()`, `pvr_mips_wrapper_init()`, `pvr_mips_get_fw_addr_with_offset()`, `pvr_fw_defs_mips`.
- Dependencies: uses generic ELF loader (`pvr_fw_process_elf_command_stream()`), MIPS-specific boot data/layout constants, MIPS VM helpers, DMA-address extraction from FW GEM objects, and feature/quirk queries.
- Integration role: after generic section loading, it patches the boot data block with stack physical address, register base, and page-table DMA addresses, then programs hardware remap registers so the MIPS FW sees its boot code/data/exceptions at expected addresses.
- Risks: strong dependence on exact firmware layout entries (`MIPS_BOOT_CODE`, `MIPS_BOOT_DATA`, `MIPS_EXCEPTIONS_CODE`, `MIPS_STACK`); wrapper init assumes physical bus width > 32 and has a quirk-specific remap workaround path.
- Study notes: unlike META, MIPS uses fixed data address placement (`has_fixed_data_addr = true`) and processor-specific pagetable state stored in `processor_data.mips_data`.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_mips.h`
- Purpose: declares the MIPS-specific per-device firmware state.
- Important symbols/configuration: `PVR_MIPS_PT_PAGE_COUNT` and `struct pvr_fw_mips_data`, including pagetable pages, CPU mapping, DMA addresses, boot/exception DMA addresses, cache policy, and PFN mask.
- Dependencies: uses MIPS FW constants from `pvr_rogue_mips.h` and `PAGE_SIZE`.
- Integration role: `pvr_fw_device.processor_data.mips_data` points at this state so the MIPS backend can patch boot data and program remap/page-table related registers.
- Risks: page-count math depends on 4K firmware page size versus host `PAGE_SIZE`; the arrayed DMA/page bookkeeping must stay consistent with `pvr_vm_mips` code not shown here.
- Study notes: this header is the best clue that MIPS firmware boot uses a driver-built pagetable rather than the simpler shared-kernel-VM path used by META/RISC-V.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_riscv.c`
- Purpose: RISC-V-specific firmware backend for heap sizing, shared VM mapping, boot remap register setup, ELF-based image loading, and boot-data patch-up for optional coremem sections.
- Important symbols/configuration: `ROGUE_FW_HEAP_RISCV_SHIFT`, `ROGUE_FW_HEAP_RISCV_SIZE`, `struct rogue_riscv_fw_boot_data`, `pvr_riscv_wrapper_init()`, `pvr_riscv_fw_process()`, `pvr_riscv_get_fw_addr_with_offset()`, `pvr_fw_defs_riscv`.
- Dependencies: uses generic ELF loader, shared VM mapping helpers, FW object GPU/FW address helpers, and RISC-V CR macros.
- Integration role: much lighter than MIPS/META. It loads ELF segments, writes coremem object addresses/sizes into the FW data block, and programs region remaps for bootloader code/data.
- Risks: assumes the FW data block begins with `struct rogue_riscv_fw_boot_data`; cacheability is address-encoded, so incorrect region base selection would silently mis-map cached vs uncached data.
- Study notes: compare with META/MIPS to see the architecture abstraction in practice: shared generic loader, but different `wrapper_init`, address encoding, and boot metadata handling.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_startstop.c`
- Purpose: hardware sequencing for firmware processor startup and shutdown.
- Important symbols/configuration: `rogue_axi_ace_list_init()`, `rogue_bif_init()`, `rogue_slc_init()`, `pvr_fw_start()`, `pvr_fw_stop()`, `POLL_TIMEOUT_USEC`.
- Dependencies: relies on processor type from `pvr_fw_device`, feature/quirk detection, register read/write/poll helpers, META register access helper, and kernel VM page-catalogue DMA address.
- Integration role: called by the generic FW lifecycle after objects/boot structures are ready. It bridges driver-side FW state to actual GPU reset, wrapper, BIF, SLC, MTS, and boot control registers.
- Risks: hardware sequencing is highly order-sensitive; several conditions branch on architecture or `layout_mars`; shutdown polls many idle/status registers and can fail if any engine is stuck or a debugger keeps META halted.
- Study notes: startup leaves FW CPU in reset while common GPU blocks are brought up, then wrapper/BIF/AXI are configured before release. Shutdown is substantially more complex because it verifies quiescence across multiple subsystems.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_startstop.h`
- Purpose: declares the public FW processor start/stop hooks.
- Important symbols/configuration: `pvr_fw_start()` and `pvr_fw_stop()`.
- Dependencies: only forward-declares `struct pvr_device`.
- Integration role: used by `pvr_fw.c` during init, teardown, and boot-time error unwind.
- Risks: none in the header itself; semantics are hardware-critical in the implementation.
- Study notes: tiny but important API boundary between lifecycle orchestration and register-sequencing code.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_trace.c`
- Purpose: firmware trace buffer allocation, log-type update commands, debugfs exposure, and decoding of circular firmware trace buffers into seq-file output.
- Important symbols/configuration: module param `init_fw_trace_mask`, `validate_group_mask()`, `tracebuf_ctrl_init()`, `pvr_fw_trace_init()/fini()`, `update_logtype()`, `fw_trace_get_first()/get_next()`, `fw_trace_seq_show()`, and `pvr_fw_trace_debugfs_init()`.
- Dependencies: depends on FW trace buffer ABI (`pvr_rogue_fwif*.h`), FW object helpers, KCCB command submission/completion, debugfs, seq_file, and the static `stid_fmts` decode table.
- Integration role: allocates persistent no-clear trace buffers/ctrl structure during FW init, exposes one debugfs file per FW thread plus `trace_mask`, and lets users change firmware logging groups at runtime.
- Risks: trace parsing assumes the copied buffer is internally consistent; unmatched SF IDs terminate decoding; `validate_group_mask(NULL, mask)` is called from the module-param setter even though the helper logs through `from_pvr_device(pvr_dev)`, which looks unsafe if `pvr_dev` is truly NULL in the visible code.
- Study notes: the code intentionally snapshots the ring buffer on open to avoid concurrent FW writes during readout. `PVR_BO_FW_NO_CLEAR_ON_RESET` preserves trace data across hard reset.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_trace.h`
- Purpose: declares the firmware trace state objects.
- Important symbols/configuration: `struct pvr_fw_trace_buffer` and `struct pvr_fw_trace`, with per-thread buffers, FW control object/mapping, and `group_mask`.
- Dependencies: uses FW trace ABI types and `struct pvr_fw_object`.
- Integration role: embedded in `struct pvr_fw_device`; initialized by `pvr_fw_trace_init()` and consumed by debugfs helpers and SYSINIT setup.
- Risks: trace buffer mappings are long-lived and must stay consistent with `tracebuf_ctrl` bookkeeping across reset.
- Study notes: this header is useful for understanding the relationship between the control structure and the actual per-thread data buffers.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_util.c`
- Purpose: shared ELF segment loader for firmware backends.
- Important symbols/configuration: `pvr_fw_process_elf_command_stream()`.
- Dependencies: uses ELF32 program headers, `pvr_fw_find_mmu_segment()` to translate firmware virtual addresses into host pointers for code/data/coremem allocations, and DRM logging.
- Integration role: reused by MIPS and RISC-V backends to populate already-allocated FW section buffers from ELF `PT_LOAD` segments.
- Risks: no explicit ELF header sanity checks are visible here before trusting `e_phoff`/`e_phnum`/`p_offset`; correctness depends on outer validation and on `pvr_fw_find_mmu_segment()` rejecting bad ranges.
- Study notes: unlike META’s custom `.ldr` parser, this is straightforward “copy file bytes, zero bss tail” logic.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_gem.c`
- Purpose: PowerVR GEM/shmem implementation: object creation, export/mmap policy, CPU mapping with cache sync, zeroing, handle conversion, and DMA-address lookup.
- Important symbols/configuration: `pvr_gem_object_flags_validate()`, `pvr_gem_object_create()`, `pvr_gem_object_vmap()/vunmap()`, `pvr_gem_get_dma_addr()`, `PVR_BO_CPU_CACHED` handling, and the custom `drm_gem_object_funcs`.
- Dependencies: built on DRM shmem GEM helpers, DMA-buf export, reservation locks, sg_table syncing, and device DMA coherency attributes.
- Integration role: this is the memory substrate used by FW objects, free lists, HWRT structures, and likely user BOs. Firmware code relies heavily on its zeroed allocation and cache-coherent vmap/vunmap behavior.
- Risks: object zeroing happens immediately after creation and before most higher-level setup; `pvr_gem_get_dma_addr()` assumes `sgt` exists; CPU cache sync correctness depends on `PVR_BO_CPU_CACHED` and SG mapping state.
- Study notes: the driver’s security/ownership rules show up here: FW-protected BOs cannot be exported or userspace-mapped, and invalid flag combinations are rejected centrally.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_gem.h`
- Purpose: public GEM wrapper declarations, kernel-only BO flag definitions, and conversion helpers between DRM/shmem/PowerVR object types.
- Important symbols/configuration: `PVR_BO_CPU_CACHED`, `PVR_BO_FW_NO_CLEAR_ON_RESET`, `PVR_BO_FW_FLAGS_DEVICE_CACHED/UNCACHED`, `struct pvr_gem_object`, and inline get/put/size/vmap SG-table helpers.
- Dependencies: includes UAPI BO flags, rogue heap/meta headers, DRM GEM/shmem, SG tables, and standard kernel types.
- Integration role: shared by nearly every subsystem that allocates or maps device memory. It encodes the policy distinction between public UAPI bits and driver-private kernel bits.
- Risks: `flags` is treated as immutable after creation, so all caching/protection semantics must be chosen correctly up front; comments mention “shem_gem” typo but intent is clear.
- Study notes: the flag documentation is high value because many later APIs implicitly depend on “FW objects imply `DRM_PVR_BO_PM_FW_PROTECT` and usually WC CPU mappings.”

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_hwrt.c`
- Purpose: creates and tears down HWRT datasets used by render jobs, including common HWRT state, per-RT data, optional multi-render-target helpers, and free-list association.
- Important symbols/configuration: `struct pvr_rt_mtile_info`, helper encoders `get_cr_isp_mtile_size_val()`, `get_cr_multisamplectl_val()`, `get_cr_te_aa_val()`, `hwrt_init_common_fw_structure()`, `hwrt_data_init_fw_structure()`, `pvr_hwrt_dataset_create()`.
- Dependencies: depends on free lists for PM memory, FW object creation/cleanup, GPU feature queries for tile/sample layout, CR register field macros, and UAPI creation args.
- Integration role: converts userspace render-target geometry and buffer addresses into firmware-visible HWRT structures. Jobs later reference `hwrt->fw_obj`, and freelist reconstruction updates attached HWRT firmware state.
- Risks: correctness is geometry/sample-layout sensitive; the minimum free-list size check happens only on the local freelist; teardown warns on FW cleanup failure but proceeds; per-layer optional allocations must unwind cleanly.
- Study notes: separate the “common immutable render-target geometry/control block” from each `struct pvr_hwrt_data` instance. The freelist link is important because HWRT state must be reset when a freelist is reconstructed.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_hwrt.h`
- Purpose: declares HWRT dataset/data structures and lookup/refcount helpers.
- Important symbols/configuration: `struct pvr_hwrt_data` with FW object plus optional SRTC/RAA objects, and `struct pvr_hwrt_dataset` with common FW object, shared common data, RT data array, freelists, and `max_rts`.
- Dependencies: depends on `pvr_device`, `pvr_free_list`, `pvr_fw_object`, and FW shared ABI types.
- Integration role: jobs consume `pvr_hwrt_data`; render-context submissions hold dataset refs via lookup helpers; free lists keep a list node per HWRT for reconstruction/HWR recovery.
- Risks: `pvr_hwrt_data_lookup()` returns an element pointer while holding the dataset ref; callers must pair with `pvr_hwrt_data_put()` rather than freeing the element directly.
- Study notes: static assertions in the `.c` file fix array sizes to firmware ABI constants, so this header represents a fairly tight ABI coupling.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_job.c`
- Purpose: job creation and submission pipeline: copy/process command streams, build FW command payloads by job type, resolve context/HWRT references, prepare sync dependencies, lock reservations, pair geometry/fragment jobs, and push work to scheduler queues.
- Important symbols/configuration: `create_job()`, `pvr_job_process_stream()`, the four `*_job_fw_cmd_init()` functions, `prepare_job_syncs()`, `prepare_job_resvs_for_each()`, `pvr_jobs_link_geom_frag()`, and `pvr_submit_jobs()`.
- Dependencies: ties together contexts, queues/scheduler, stream decoders, HWRT, GEM reservation objects, sync objects/fences, MMU flushing, and FW command structs from `pvr_rogue_fwif*`.
- Integration role: this is the bridge from ioctl job submission to scheduler-ready `struct pvr_job` objects with firmware command payloads and correct cross-object dependencies.
- Risks: many moving parts share lifetime and ordering constraints; geometry/fragment pairing mutates dependency structure and transfers KCCB-fence responsibility; job submission comments explicitly say everything after fence exposure “must succeed,” so late failures would be serious.
- Study notes: trace the submission phases in order: user copy -> job creation -> MMU flush -> sync dependency prep -> reservation locking -> geom/frag pairing -> reservation fence update -> queue push.

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_job.h`
- Purpose: declares the scheduler job object and small PM/lifetime helpers.
- Important symbols/configuration: `struct pvr_job` fields for scheduler base, refs, job type/id, optional paired job, CCCB/KCCB/done fences, owning context/device, FW command payload, optional HWRT, and PM reference state.
- Dependencies: uses DRM scheduler types, GEM, PM helpers, and forward declarations for context/device/file/HWRT/queue.
- Integration role: shared job representation used by submission code and queue/scheduler code elsewhere. The `paired_job` contract is central for geometry+fragment atomic FW submission.
- Risks: header comment says `@cccb_fence` but field text in struct spells `cccb_fence`; PM helpers rely on callers never double-release or bypass `has_pm_ref`.
- Study notes: this file is the quickest way to understand what the scheduler must carry per submitted workload and how render jobs differ from compute/transfer via optional `hwrt` and pairing.
