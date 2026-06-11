## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.c`
- Purpose: central GFX/compute control path for AMDGPU. It manages queue bitmap policy, KIQ/KCQ/KGQ setup, MQD allocation, GFXOFF power gating, RAS hooks, sysfs/debugfs controls, cleaner-shader isolation, and power-profile/idleness handling.
- Important symbols/configuration: queue bit helpers (`amdgpu_gfx_mec_queue_to_bit`, `amdgpu_queue_mask_bit_to_mec_queue`), policy gates (`amdgpu_async_gfx_ring`, `amdgpu_compute_multipipe`, `amdgpu_num_kcq`), KIQ lifecycle (`amdgpu_gfx_kiq_*`), MQD SW state (`amdgpu_gfx_mqd_sw_init/fini`), GFXOFF request counting (`gfx_off_req_count`), isolation sysfs (`enforce_isolation`, `run_cleaner_shader`), XCP partition sysfs, reset-mask sysfs, and debugfs sched masks.
- Dependencies: heavily coupled to `amdgpu_ring`, BO/kernel allocations, MES legacy queue map/unmap, XCP/XCC topology, DPM/SMU power APIs, RAS/IRQ plumbing, KFD scheduler hooks, runtime PM, and firmware headers for CP microcode parsing.
- Integration role: this is the orchestration layer between low-level per-ASIC callbacks (`kiq_pm4_funcs`, `adev->gfx.funcs`) and user/driver-visible control planes (sysfs/debugfs, runtime queue enablement, RAS, isolation). Other blocks populate structures declared in `amdgpu_gfx.h`; this file applies shared policy.
- Risks: several state machines are delicate and reference-count based (`gfx_off_req_count`, `userq_sch_req_count`), so imbalance bugs are only caught by `WARN_ON_ONCE`; KIQ register access and TLB-like waits spin/poll around reset/IRQ edge cases; MQD init has partial-allocation failure paths that can leave earlier allocations for later cleanup; `queue_mask` is `u64`, and code explicitly warns future hardware with >64 set-resource bits would need redesign.
- Study notes: trace the lifecycle in this order: queue acquisition -> KIQ init -> MQD init -> queue map/unmap -> sysfs/debugfs controls. The isolation path is especially important: ring begin/end hooks gate KFD scheduling, and `amdgpu_gfx_enforce_isolation_handler` decides when user queues resume.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.h`
- Purpose: type/constant/prototype header for the GFX IP block.
- Important symbols/configuration: queue limits (`AMDGPU_MAX_GFX_QUEUES`, `AMDGPU_MAX_COMPUTE_QUEUES`), partition enums (`SPX/DPX/TPX/QPX/CPX`), `struct amdgpu_gfx`, `struct amdgpu_mec`, `struct amdgpu_me`, `struct amdgpu_kiq`, `struct kiq_pm4_funcs`, `struct amdgpu_gfx_funcs`, and cleaner-shader/isolation state inside `struct amdgpu_gfx`.
- Dependencies: pulls in ring, RLC, IMU, RAS, SOC15, ring-mux, and XCP headers; the struct layout is a dependency hub for many other AMDGPU subsystems.
- Integration role: defines the shared ABI between generic GFX code and per-ASIC implementations. Function tables here are what backend IP blocks fill so `amdgpu_gfx.c` can stay mostly generation-agnostic.
- Risks: many fixed-size arrays are keyed by compile-time maxima (`AMDGPU_MAX_GC_INSTANCES`, `AMDGPU_MAX_GFX_RINGS`, `MAX_XCP`), so topology scaling depends on those ceilings. Macros like `NUM_XCC` and helper inlines assume callers provide consistent topology metadata.
- Study notes: `struct amdgpu_gfx` is the anchor. Read it top-to-bottom to see firmware state, ring arrays, queue ownership bitmaps, RAS hooks, partitioning, and cleaner-shader enforcement in one place.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfxhub.h`
- Purpose: tiny interface header for GFXHUB-specific VM/GART operations.
- Important symbols/configuration: `struct amdgpu_gfxhub_funcs` exposes callbacks for FB location, MC offset, VM PT setup, GART enable/disable, fault defaults, init, XGMI info, UTCL2 harvest, mode2 save/restore, and halt.
- Dependencies: all callbacks operate on `struct amdgpu_device`; implementations live in generation-specific GFXHUB code not shown here.
- Integration role: lets common GMC/VM code talk to the graphics VM hub through a narrow per-ASIC vtable.
- Risks: there are no defaults or wrappers here, so missing callback setup elsewhere will fail at runtime rather than compile time.
- Study notes: this file is purely an interface surface; it matters mainly when mapping call sites back to per-ASIC gfxhub implementations.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.c`
- Purpose: shared GPU memory-controller logic: VRAM/GART/AGP placement, PDE/PTE helpers, PDB0 setup, VM fault filtering and retry handling, TLB flush paths, RAS init aggregation, TMZ/noretry policy, NPS memory partition sysfs/request flow, and VRAM info queries.
- Important symbols/configuration: `amdgpu_gmc_pdb0_alloc/init_pdb0`, `amdgpu_gmc_vram_location/sysvm_location/gart_location/agp_location`, retry-fault filter ring/hash (`amdgpu_gmc_filter_faults*`), VM invalidation engine allocation bitmap `AMDGPU_VMHUB_INV_ENG_BITMAP`, KIQ-based PASID flush (`amdgpu_gmc_flush_gpu_tlb_pasid`), TMZ and noretry policy setters, and memory-partition sysfs handlers (`current_memory_partition`, `available_memory_partition`).
- Dependencies: TTM/BO APIs, IRQ/IH timestamping, VM fault handling, reset-domain locking, KIQ ring PM4 callbacks, XGMI hive state, PSP memory-partition requests, atom firmware VRAM info, and discovery/ACPI NUMA helpers.
- Integration role: this is the shared GMC policy layer between generic VM/memory-management code and ASIC-specific `gmc_funcs`/`vmhub` implementations. It also exposes operator-visible partition controls through sysfs.
- Risks: many branches depend on exact IP versions and virtualization/XGMI topology; fault filtering relies on timestamp ordering and reuse of a compact ring/hash structure, so correctness is subtle; NPS mode writes only stage a request and require driver reload; TLB flush path selection depends on multiple readiness flags and reset semaphores.
- Study notes: the file breaks cleanly into three themes: address-space layout, VM fault/TLB control, and memory partitioning. The NPS/XGMI logic is the least self-contained because it bridges discovery, firmware, and hive coordination.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.h`
- Purpose: declarations and core data structures for the GPU memory controller and VM hubs.
- Important symbols/configuration: VA-hole macros (`AMDGPU_GMC_HOLE_*`), fault filter sizing constants, `enum amdgpu_memory_partition`, `struct amdgpu_vmhub`, `struct amdgpu_gmc_funcs`, `struct amdgpu_mem_partition_info`, `struct amdgpu_gmc_memrange`, and the large `struct amdgpu_gmc`.
- Dependencies: ties together IRQ, XGMI, RAS, VM, BO, and firmware-facing GMC operations.
- Integration role: this is the main shared state contract used by GMC implementations, VM management, TTM placement, fault handling, and sysfs partition management.
- Risks: several macros assume an `adev` symbol is in scope, which is convenient but brittle; `struct amdgpu_gmc` mixes topology, runtime state, register snapshots, and policy flags, so consumers must update fields consistently across reset and init paths.
- Study notes: focus on `amdgpu_gmc_funcs` first, then `struct amdgpu_gmc` fields that back the functions in `amdgpu_gmc.c` such as aperture addresses, fault-ring state, partition metadata, and KIQ flush policy flags.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c`
- Purpose: TTM resource manager for GTT/GART space, plus simple GTT usage sysfs reporting.
- Important symbols/configuration: `GART_ENTRY_WITHOUT_BO_COLOR`, sysfs attrs `mem_info_gtt_total`/`mem_info_gtt_used`, manager callbacks (`amdgpu_gtt_mgr_new/del/intersects/compatible/debug`), and helper APIs for non-BO GART allocations (`amdgpu_gtt_mgr_alloc_entries/free_entries/recover`).
- Dependencies: built on `ttm_range_manager`, `drm_mm`, and AMDGPU memory-manager state (`adev->mman.gtt_mgr`, `adev->gmc.gart_size`).
- Integration role: provides the address-space allocator for TTM TT resources and for special GART mappings that are not attached to a normal GTT BO.
- Risks: `amdgpu_gtt_mgr_new` only enforces global usage limits for non-temporary placements; entries without `lpfn` are created without immediate DRM MM insertion and rely on later handling; `amdgpu_gtt_mgr_fini` silently returns if eviction fails, leaving teardown incomplete.
- Study notes: the special “without BO color” path is important because it distinguishes ordinary TT BO mappings from ad hoc GART entries used elsewhere in the driver.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hdp.c`
- Purpose: HDP shared helpers for RAS registration and cache flush/invalidate dispatch.
- Important symbols/configuration: `amdgpu_hdp_ras_sw_init`, `amdgpu_hdp_generic_flush`, `amdgpu_hdp_invalidate`, and `amdgpu_hdp_flush`.
- Dependencies: RAS block registration, KFD MMIO remap registers, NBIO `get_memsize`, and either `asic_funcs` or `hdp.funcs` callback tables.
- Integration role: bridges common code to ASIC-specific HDP cache maintenance, with a generic MMIO fallback for flush.
- Risks: the generic flush fallback writes directly through a remapped MMIO register and depends on side effects from `get_memsize`; invalidate/flush silently prefer `asic_funcs` over `hdp.funcs`, so callback layering matters.
- Study notes: this file is intentionally thin; the real behavior depends on which callback table is populated on the device.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hdp.h`
- Purpose: HDP interface/type definitions.
- Important symbols/configuration: `struct amdgpu_hdp_ras`, `struct amdgpu_hdp_funcs`, `struct amdgpu_hdp`, and prototypes for RAS init plus flush/invalidate helpers.
- Dependencies: includes RAS common types.
- Integration role: defines the HDP vtable and per-device state used by `amdgpu_hdp.c` and ASIC-specific HDP blocks.
- Risks: no defensive wrappers around function pointers here; correctness depends on callers choosing between `asic_funcs` and `hdp.funcs` consistently.
- Study notes: read alongside `amdgpu_hdp.c`; there is little standalone logic in the header.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hmm.c`
- Purpose: HMM/MMU-notifier support for userptr memory in graphics and KFD/HSA paths.
- Important symbols/configuration: two invalidate callbacks (`amdgpu_hmm_invalidate_gfx` and `_hsa`), notifier registration/unregistration, `amdgpu_hmm_range_get_pages`, `amdgpu_hmm_range_valid`, and small alloc/free helpers for `struct amdgpu_hmm_range`.
- Dependencies: `mmu_interval_notifier`, `hmm_range_fault`, KFD userptr eviction, `dma_resv` waiting, and BO ownership/reference helpers.
- Integration role: keeps GPU access coherent with CPU page-table changes. GFX waits for outstanding BO work; HSA evicts user queues/BO state more aggressively.
- Risks: registration always uses `current->mm`, so caller context matters; `amdgpu_hmm_range_get_pages` can allocate large PFN arrays and loops on `-EBUSY` until a timeout; failure cleanup is manual and split across multiple labels.
- Study notes: the GFX/HSA split is the key design point. GFX invalidation blocks on reservations; HSA invalidation hands off to KFD eviction.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hmm.h`
- Purpose: HMM public interface plus config-dependent stubs.
- Important symbols/configuration: `struct amdgpu_hmm_range`, `amdgpu_hmm_range_get_pages`, and `CONFIG_HMM_MIRROR` gated APIs for range validation/allocation and notifier registration.
- Dependencies: Linux HMM and MMU notifier headers.
- Integration role: lets the rest of AMDGPU compile regardless of HMM support by providing `-ENODEV`/no-op fallbacks.
- Risks: when `CONFIG_HMM_MIRROR` is off, callers must handle `NULL` ranges and `false` validity; the warning text points at config issues but runtime paths still degrade to disabled behavior.
- Study notes: the fallback stubs are part of the ABI contract; review callers for graceful handling of the disabled case.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_i2c.c`
- Purpose: AMDGPU I2C bus support for both hardware AtomBIOS-backed buses and software bit-banged GPIO buses, plus router programming helpers for DDC/CD muxes.
- Important symbols/configuration: bit-bang pre/post transfer GPIO sequencing, `amdgpu_i2c_create`, `amdgpu_i2c_init/fini/lookup`, and router helpers `amdgpu_i2c_router_select_ddc_port` / `_cd_port`.
- Dependencies: Linux I2C core, AtomBIOS/DP helpers, GPIO-style MMIO register access, DRM connector/router metadata, and module parameter `amdgpu_hw_i2c`.
- Integration role: provides display/DDC-side I2C transport used by connector probing, EDID reads, and board-specific mux/router programming.
- Risks: router helper failures are silently ignored; `amdgpu_i2c_fini` only nulls stored pointers and relies on adapter lifetime being managed elsewhere; bit-banged mode directly manipulates pad registers and assumes correct register masks in `amdgpu_i2c_bus_rec`.
- Study notes: `amdgpu_i2c_create` is the main branch point: hardware I2C goes through AtomBIOS callbacks; otherwise the file sets up standard `i2c-algo-bit` hooks.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_i2c.h`
- Purpose: public I2C helper declarations.
- Important symbols/configuration: creation, init/fini, lookup, and router-selection prototypes.
- Dependencies: depends on types declared elsewhere (`amdgpu_i2c_chan`, `amdgpu_device`, `amdgpu_connector`).
- Integration role: exposes the display-side I2C utility surface to other AMDGPU files.
- Risks: `amdgpu_i2c_destroy` is declared but not present in the provided implementation subset, so its actual ownership/cleanup behavior is outside this prompt.
- Study notes: useful mainly as a map of externally consumed entry points.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ib.c`
- Purpose: indirect-buffer allocation, submission, pool management, IB self-tests, and SA debugfs reporting.
- Important symbols/configuration: `amdgpu_ib_get/free`, `amdgpu_ib_schedule`, IB pools (`AMDGPU_IB_POOL_*`), ring test timeouts, and debugfs `amdgpu_sa_info`.
- Dependencies: SA BO suballocator, ring callback table (`emit_ib`, `emit_mem_sync`, `emit_frame_cntl`, etc.), VM flush logic, job/fence objects, HDP flush/invalidate helpers, and ring test hooks.
- Integration role: this is the generic submission composer that turns prepared IBs plus job metadata into ring packets, fences, VM flushes, context-switch state, and optional secure/shadow sequences.
- Risks: `amdgpu_ib_schedule` is dense and callback-driven, so behavior changes by ring type and ASIC; job-less test submissions allocate their own fence object and have a separate cleanup path; primary GFX ring IB test failure disables acceleration, while other ring failures only mark those schedulers not ready.
- Study notes: read `amdgpu_ib_schedule` in phases: allocate ring space -> decide pipeline/VM flush -> emit frame/IBs -> emit fence -> commit. The `status` bits and `need_ctx_switch` gating explain most of the packet sequencing.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ids.c`
- Purpose: PASID allocation/freeing and VMID management for GPU virtual memory contexts.
- Important symbols/configuration: cyclic xarray PASID allocator (`amdgpu_pasid_alloc/free`), delayed PASID free via fence callback, VMID compatibility helpers, idle/reserved/reused VMID grab paths, reserved VMID management, reset helpers, and VMID manager init/fini.
- Dependencies: xarray, dma-fence/dma-resv, `amdgpu_sync`, VM/job/ring structures, fence contexts, and VM manager topology (`first_kfd_vmid`, `concurrent_flush`).
- Integration role: provides the per-process/per-VM addressing identifiers that tie user VMs to VM page tables and hub-local VMID slots during submission.
- Risks: correctness depends on subtle fence-context comparisons and LRU ordering; fairness is partly enforced by `ring->vmid_wait`; reserved VMID support is singleton per VM hub manager; GC/MMHUB generation differences alter how many VMIDs are managed.
- Study notes: the VMID grab path is the main logic to study. It first looks for an idle slot, then prefers reserved or reusable VMIDs, and finally decides whether a TLB flush or GDS switch is needed.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ids.h`
- Purpose: declarations and state structs for PASID and VMID management.
- Important symbols/configuration: `AMDGPU_NUM_VMID`, `struct amdgpu_vmid`, `struct amdgpu_vmid_mgr`, and public APIs for PASID and VMID lifecycle.
- Dependencies: mutexes, lists, dma-fence, and `amdgpu_sync`.
- Integration role: defines the shared state layout consumed by submission, VM management, and reset paths.
- Risks: the fixed 16-VMID maximum is encoded at the type level, so any future hardware expansion would need a broader redesign than just changing runtime counts.
- Study notes: `struct amdgpu_vmid` fields mirror the checks in `amdgpu_ids.c`: owner, last flush, flushed updates, GDS/GWS/OA allocation state, PASID, and mapping fence.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ih.c`
- Purpose: shared interrupt-handler ring allocation, teardown, software injection, processing, checkpoint waiting, and IV decode helpers.
- Important symbols/configuration: `amdgpu_ih_ring_init/fini`, `amdgpu_ih_ring_write`, `amdgpu_ih_wait_on_checkpoint_process_ts`, `amdgpu_ih_process`, `amdgpu_ih_decode_iv_helper`, and ring naming.
- Dependencies: DMA coherent allocation or GTT BO + writeback slots, IRQ dispatch, reset-domain scheduling, wait queues, and device-specific IH function table for get/set/decode.
- Integration role: acts as the generic ring-buffer machinery beneath ASIC-specific IH register programming and interrupt decode callbacks.
- Risks: software ring writes intentionally drop updates on overflow and only warn once in some configurations; processing is capped per pass and restarts if `wptr` moved; overflow on SR-IOV runtime can escalate into reset-domain work scheduling.
- Study notes: two allocation modes matter: direct coherent DMA (`use_bus_addr`) versus BO-backed storage plus WB shadows. The checkpoint helper is important for fault-filter code that needs “processed up to here” guarantees.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ih.h`
- Purpose: IH ring data structures, helper macros, and function declarations.
- Important symbols/configuration: ring-size constants, `struct amdgpu_ih_regs`, `struct amdgpu_ih_ring`, timestamp wrap helpers, `struct amdgpu_ih_funcs`, and accessor macros like `amdgpu_ih_get_wptr`.
- Dependencies: consumed by IRQ code and ASIC-specific IH implementations.
- Integration role: defines the generic IH ABI between common code and per-ASIC register programming/IV decode logic.
- Risks: the `amdgpu_ih_decode_iv` macro as shown references `ih` without taking it as a parameter, which looks error-prone or unused; timestamp comparisons rely on a 48-bit wrap convention and must match hardware encoding.
- Study notes: `processed_timestamp`, `wait_process`, and `overflow` are the fields that matter for higher-level synchronization and recovery, not just interrupt dispatch.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_imu.h`
- Purpose: header-only interface for the IMU block and related RLC RAM golden programming metadata.
- Important symbols/configuration: `enum imu_work_mode`, `struct amdgpu_imu_funcs`, `struct imu_rlc_ram_golden`, and `IMU_RLC_RAM_GOLDEN_VALUE`.
- Dependencies: uses `struct amdgpu_device`; implementations are outside this subset.
- Integration role: defines the per-ASIC callback surface for IMU microcode init/load/start and compute-partition switching.
- Risks: purely callback-driven, so missing implementations would surface at runtime; partition-switch support here overlaps conceptually with XCP/GFX partition code and needs consistent coordination elsewhere.
- Study notes: this file mainly signals that compute partition changes may involve IMU firmware, not just GFX sysfs logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ioc32.c`
- Purpose: 32-bit compat ioctl shim for AMDGPU DRM KMS.
- Important symbols/configuration: `amdgpu_kms_compat_ioctl`, which routes core DRM ioctls to `drm_compat_ioctl` and AMDGPU-private commands to `amdgpu_drm_ioctl`.
- Dependencies: Linux compat layer, DRM ioctl numbering, and AMDGPU’s primary ioctl handler.
- Integration role: ensures 32-bit userspace can issue ioctls correctly on compat kernels without duplicating AMDGPU command decoding.
- Risks: intentionally thin; correctness depends entirely on the command-number boundary (`DRM_COMMAND_BASE`) and on `amdgpu_drm_ioctl` handling compat payloads appropriately.
- Study notes: this file is a dispatch gate, not a translation layer with per-ioctl structure rewriting in the visible code.
